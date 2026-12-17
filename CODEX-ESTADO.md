# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 15:41** · publicado em **17/12/2026 15:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 15:41 · sessao a104a99a3fb0 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | proximo: reduzir | onde: bin/codex_runner_compara.py:74

**1. Já faz?** Sim, para o escopo repetido pela fatia 3. O wrapper oficial já valida a entrada e os tetos, classifica `LIMITE`, monta o prompt com sonda e anexos em ordem, recusa falhas de envelope ou raspagem com rc 4 e corta o agregado raspado em 300.000 bytes. O ganho demonstrado do runner é para a fábrica: comparar rc, efeitos e bytes entregues ao executor falso. A r3 registrou 40 casos iguais, 7 fora da fatia e 40 mutantes detectados. O placar integral da r5, a quantidade de rc errados em produção e as horas que o runner pouparia ficam [nao verificado]. `bin/codex_pergunta.sh:112–165`, `:873–911`, `:1148–1167`, `app/docs/RELATO.md:9074`, `:9084`, `bin/codex_runner_compara.py:579` (laudo r5 fornecido).

**2. Quanto afeta?** O efeito direto atribuível ao runner em cópia é **0 colabs, 0 minutos por competência e 0 exportações alteradas** pela via examinada. Esse zero vem do escopo da função e da execução isolada descrita no laudo. O total histórico por competência em produção fica [nao verificado]. Na fábrica, decorreram **1h45 de relógio** entre o despacho do runner e a colheita da r4. Horas líquidas gastas ou perdidas ficam [nao verificado]. A referência da 3b é **276 turnos e 1,208 ponto de cota** nas janelas `COLHE-AUTO`, que incluem todo o trabalho da janela. `app/docs/CORTES.md:689`, `app/docs/RELATO.md:8939`, `:9094`, `:5899`, `bin/codex_runner_compara.py:242` (laudo r5 fornecido).

- **Anexo terminado em LF.** A divergência é reproduzível. Na presença de `nota` e `nota\n`, o Bash retira o LF final de `$(realpath …)` e lê `nota`. Segundo o laudo, o Python preserva o LF e lê `nota\n`. Ocorrência em chamada real [nao verificado]. `bin/codex_pergunta.sh:164–165`, `:880`, `bin/codex_runner.py:242`, `:294` (laudo r5 fornecido).
- **Cabeçalho de `--encadeia`.** A flag tem uso real documentado. O cabeçalho atual coincidiu na sonda do laudo. O bloqueio é de cobertura: **2 de 2** casos da matriz saem com rc 2 antes do executor. Uma troca de `msg_` por `mensagem_` passaria pela matriz e poderia deixar a cadeia sem armar mesmo com rc 0. O selo do wrapper já confere `app/msg_e_p.txt` no prompt capturado. Cabeçalho divergente em uso real [nao verificado]. `bin/codex_runner_compara.py:74` (laudo r5 fornecido), `bin/codex_pergunta.sh:621–622`, `:896`, `:1185–1194`, `bin/tests/test_codex_pergunta.sh:1227–1228`, `app/docs/RELATO.md:8947`.
- **Contagem na árvore.** São **75 ocorrências literais** de `--encadeia`: 20 no código da porta e da ACORDA, 25 nos selos e 30 na documentação. Os registros nomeiam **15 voltas distintas em 6 obras**, contando despachos e resultados, com **4 armações documentadas**: RAZAO c32, UI-RESCISAO c1y, E4B c25 e BO-PILULA c1. Total de invocações reais [nao verificado]. `bin/codex_pergunta.sh:95`, `bin/acorda.py:12`, `bin/tests/test_acorda.sh:813`, `bin/tests/test_codex_n_vagas.sh:1243`, `bin/tests/test_codex_pergunta.sh:1184`, `app/docs/PROMPTS.md:3546`, `app/docs/BACKLOG.md:1534`, `app/docs/RELATO.md:495`, `:512`, `:517`, `:522`, `:550`, `:560`, `:565`, `:569`, `:586`, `:593`, `:657`, `:8947`.

**3. DECIDIDO PELA LEI, PARADA 3(c) — reduzir | contestável.** A r3 foi de **0 bloqueios** para **2 na r5**, com o mesmo arquivo no `onde:` e sem laudo na r4, conforme o histórico fornecido. Pelo corte `x_1` e pelo MENOS-E-MAIS, guardar a fatia 3 em cópia, deixar os dois achados como aviso à fábrica e voltar às fatias **1 e 3b**. A 3b tem um efeito operacional registrado para atacar: a BO-PILULA armou o RED, mas o arquivo de mensagem solto deixou a cópia suja e o recorte devolveu rc 71. A troca do wrapper exige aval novo do Ronald. `bin/codex_runner_compara.py:604`, `:74` (laudos fornecidos), `x_1_aval.txt:1`, `CLAUDE.md:175–179`, `:212–218`, `:233–238`, `app/docs/CORTES.md:689`, `app/docs/RELATO.md:8947`.

- **Continuar** fecharia os dois itens numa r6, ao custo de mais uma volta de construção e verificação para o runner em cópia. `CLAUDE.md:214–218`, `bin/codex_runner_compara.py:74` (laudo r5 fornecido).
- **Reduzir** adia a prova diferencial da cadeia válida e a paridade do anexo com LF final. O caso de borda do anexo segue na porta atual. `bin/codex_runner_compara.py:74`, `:131` (laudo r5 fornecido), `bin/codex_pergunta.sh:165`, `:880`.
- **Redesenhar** custaria refazer a prova de equivalência já acumulada para o novo desenho, inclusive os 40 casos e 40 mutantes registrados na r3. `app/docs/RELATO.md:9074`.

A árvore disponível não resolveu `HEAD` e não continha os dois arquivos do runner. As conclusões sobre a r5 vêm do laudo fornecido. O vínculo ao hash pedido e o pouso da redação do aval `x_1` ficam [nao verificado]. `CLAUDE.md:233–236`, `x_1_aval.txt:1`. [nao verificado]

## 17/12 15:40 · sessao 6929449bbbb1 · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: continuar | onde: app/escala/views.py:149

**1. A main já quebra?** A versão anterior podia mostrar um contador defasado durante uma alteração concorrente. Ela contava vínculos ativos por ID, usava zero para uma chave ausente e buscava as pessoas do painel em outra requisição. A busca rodava no navegador. O `KeyError` por desencontro entre o catálogo e os vínculos na mesma carga é regressão da candidata. A comparação usa o código anterior da cópia e os laudos da candidata. HEAD e diff da c6 conferidos diretamente [nao verificado]. `app/escala/views.py:85–96` · `app/escala/views.py:134–147` · `app/core/templatetags/hasner_filters.py:53–55` · `app/templates/escala/tipos_lista.html:192–215` · `app/docs/RELATO.md:8777` · `x_2_verif_c6.md:5–9` · `x_3_verif_c5.md:5`

Na **c5**, a criação de um tipo e de seu vínculo entre as duas leituras podia derrubar a busca textual. A **c6** passa a ler os vínculos primeiro. Se a última referência mudar de tipo ou for apagada, a porta de exclusão pode remover o tipo antes da leitura do catálogo. Apagar ou encerrar só o vínculo, com o tipo ainda presente, pode deixar a resposta daquela carga defasada. A chave ausente exige que o tipo também saia do catálogo. Há portas normais para a troca, a recusa e a exclusão. Ocorrência em produção [nao verificado]. `app/escala/alimentacao.py:150–156` · `app/colaboradores/services/vinculo.py:276–285` · `app/colaboradores/services/vinculo.py:1028–1038` · `app/chamados/services/acoes_chamado.py:143–149` · `app/escala/views.py:170–192` · `x_2_verif_c6.md:5–10`

**2. Quanto afeta?** A sombra registrou **5 colabs e 5 tipos com contagem alterada** na troca do contador de vínculos ativos pelo vínculo decidido no dia. A função real é `vinculo_do_dia`, chamada pelo carregador em lote. Esses cinco medem a mudança do contador. Colabs atingidos pela corrida, frequência e minutos de indisponibilidade por competência [nao verificado]. Pelo caminho da tela, o efeito é **0 colabs com gravado alterado e 0 minutos de folha por competência**, sem recálculo ou exportação disparados pela leitura. As ações concorrentes são gravações próprias. A exclusão do tipo pode inclusive zerar a FK `Batida.escala`, quando houver referência. Efeito dessas ações sobre dinheiro real [nao verificado]. `x_4_medida.txt:3` · `app/docs/RELATO.md:8391` · `app/escala/views.py:91–96` · `app/escala/alimentacao.py:332–343` · `app/escala/alimentacao.py:365–370` · `x_2_verif_c6.md:9` · `app/escala/services/cadastro_tipo.py:415–417` · `app/ponto/models.py:34`

Na carga atingida, **texto** pode dar 500. **Horário** pode omitir a pessoa. **Sem `q`**, o painel do tipo apagado pode dar 500 e, sem painel, o total pode ficar maior que a soma da árvore. No fragmento, o tratamento HTMX mantém a tela anterior e mostra o aviso de erro. Recarregar depois de concluídas as gravações tende a voltar com o cadastro atualizado, se a corrida não se repetir. Recarga em navegador [nao verificado]. `x_2_verif_c6.md:9` · `app/escala/views.py:149` (c6, laudo) · `app/templates/core/_dialogo.html:56–74`

**Quantos tipos?** [nao verificado]. A porta só apaga variante editável sem filhas e com **zero** vínculos, inclusive históricos. Uma variante com **um** vínculo total fica exposta à corrida se esse for o vínculo escolhido hoje e a última referência sair. Uma ordem de substituição também pode proteger o tipo. `app/escala/views.py:174–192` · `app/escala/models.py:1002` · `app/ponto/models.py:1143–1149`

**3. Decisão.** **DECIDIDO PELA LEI CLAUDE.md 7b, PRINCÍPIO — continuar | contestável.** Os dois laudos têm um bloqueio no mesmo arquivo, o que dispara o item (c). O 7b barra regressão da volta e manda bloquear na dúvida. O aval permite reduzir abaixo de 10 colabs e sem dinheiro errado exportado. Os cinco da sombra medem outra coisa, então o limite para a corrida segue [nao verificado]. A obra mantém o escopo. O pouso espera a cura da leitura concorrente, a inteira e o smoke de clique. `CLAUDE.md:162–174` · `CLAUDE.md:211–219` · `CLAUDE.md:233–238` · `x_1_aval.txt:1` · `x_2_verif_c6.md:1` · `x_3_verif_c5.md:1` · `app/docs/BACKLOG.md:1915`

**4. Cura de uma linha.** Não há cura completa de uma linha demonstrada. Trocar `textos[...]` por `.get()` pode evitar aquele `KeyError`, mas deixa o acesso por `por_id` e a divergência entre total e árvore. A cura precisa manter filtro, contador, árvore e painel coerentes com os vínculos carregados. `x_2_verif_c6.md:9` · `app/docs/LEIS.md:59–60`

**Sonda para o shell Django existente.** Usa o schema da sombra em `SONDA_SCHEMA`, uma transação PostgreSQL somente leitura e a função real do vínculo do dia. Imprime apenas agregados. `tipos_com_ultimo_vinculo_do_dia` mede a exposição cadastral, e a sonda inteira fica [nao verificado] quanto à execução. `app/config/settings/saas.py:83–95` · `app/escala/views.py:91–96` · `app/escala/views.py:174–192` · `app/escala/alimentacao.py:332–343` · `app/ponto/models.py:1143–1149`

```python
import json
import os
from collections import Counter

from django.db import connection, transaction
from django.db.models import Exists, OuterRef
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from escala.alimentacao import vinculos_do_dia_carregado
from escala.models import EscalaColaborador, TipoEscala
from ponto.models import OrdemSubstituicao

with schema_context(os.environ["SONDA_SCHEMA"]), transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    hoje = timezone.localdate()
    ids = list(Colaborador.objects.values_list("pk", flat=True))
    decididos = vinculos_do_dia_carregado(ids, hoje)
    pares_hoje = Counter(
        (cid, ec.tipo_escala_id) for cid, ec in decididos.items() if ec is not None
    )

    referencias = Counter()
    pares_main = Counter()
    for cid, tid, ativa in EscalaColaborador.objects.values_list(
        "colaborador_id", "tipo_escala_id", "ativa"
    ).iterator():
        referencias[tid] += 1
        if ativa:
            pares_main[cid, tid] += 1

    variantes = set(
        TipoEscala.objects.filter(editavel=True, template_pai__isnull=False)
        .filter(~Exists(TipoEscala.objects.filter(template_pai_id=OuterRef("pk"))))
        .filter(~Exists(OrdemSubstituicao.objects.filter(
            tipo_escala_efetiva_id=OuterRef("pk")
        )))
        .values_list("pk", flat=True)
    )
    uso_main = Counter()
    uso_hoje = Counter()
    for (_, tid), n in pares_main.items():
        uso_main[tid] += n
    for (_, tid), n in pares_hoje.items():
        uso_hoje[tid] += n

    expostos = {(cid, tid) for cid, tid in pares_hoje
                if tid in variantes and referencias[tid] == 1}
    print(json.dumps({
        "data": hoje.isoformat(),
        "colabs_com_contagem_alterada": len({
            cid for cid, tid in pares_main.keys() | pares_hoje.keys()
            if pares_main[cid, tid] != pares_hoje[cid, tid]
        }),
        "tipos_com_contagem_alterada": sum(
            uso_main[tid] != uso_hoje[tid]
            for tid in uso_main.keys() | uso_hoje.keys()
        ),
        "tipos_excluiveis_agora": sum(referencias[tid] == 0 for tid in variantes),
        "tipos_com_um_vinculo_total": sum(referencias[tid] == 1 for tid in variantes),
        "tipos_com_ultimo_vinculo_do_dia": len({tid for cid, tid in expostos}),
        "colabs_com_ultimo_vinculo_do_dia": len({cid for cid, tid in expostos}),
    }))
```

## 17/12 15:39 · sessao 5bc8de0ed577 · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: reduzir | onde: bin/codex_runner_compara.py:74

**Já faz?** O Bash é a porta oficial e já monta o prompt, chama o envelope de sonda, raspa os anexos, corta o raspado em 300.000 bytes e trata `LIMITE` e os retornos do construtor. Também já grava o plano e arma a cadeia após o commit. A fatia 3 acrescenta uma implementação Python em cópia e uma matriz que compara os bytes do stdin e verifica se os testes detectam mutações. Ganho funcional em produção, quantidade de RCs errados corrigíveis pelo runner e horas que ele pouparia [nao verificado]. `.claude/skills/codex-e-agentes/SKILL.md:17`, `bin/codex_pergunta.sh:873`, `bin/codex_pergunta.sh:884`, `bin/codex_pergunta.sh:1148`, `bin/codex_pergunta.sh:1185`, `bin/codex_runner_compara.py:492`, `app/docs/CORTES.md:689`.

**Quanto afeta?** Pela função da fatia 3, **0 colabs e 0 minutos por competência de efeito direto**, com **0 exportações alteradas pelo runner em cópia**. É uma conclusão de escopo da porta, cuja troca exige aval novo. O impacto indireto em produção por competência [nao verificado]. `bin/codex_pergunta.sh:1073`, `bin/codex_pergunta.sh:1088`, `app/docs/RELATO.md:8951`, `app/docs/CORTES.md:689`.

- **Anexo terminado em quebra de linha.** A sonda do laudo reproduziu a divergência. Com `nota` e `nota\n` lado a lado, o `-f` valida `nota\n`, mas `$(realpath …)` perde o LF final e o Bash lê `nota`. Segundo o laudo, o Python preserva o LF e lê `nota\n`. Ocorrência em uso real [nao verificado]. `bin/codex_pergunta.sh:164`, `bin/codex_pergunta.sh:165`, `bin/codex_pergunta.sh:880`, `bin/codex_runner.py:242`, `bin/codex_runner.py:294`.
- **Cabeçalho de `--encadeia`.** A sonda do laudo encontrou a linha `COMMIT:` igual nos dois lados. O bloqueio é de cobertura. Os **2** casos da matriz saem com `rc 2` antes do executor, deixando passar a troca de `msg_` por `mensagem_`. O selo do Bash já tem um caso positivo que exige `app/msg_e_p.txt` no cabeçalho. A cadeia tem uso real registrado, com armação em UI-RESCISAO c1y e BO-PILULA c1. Cabeçalho divergente em uso real [nao verificado]. `bin/codex_runner_compara.py:74`, `bin/codex_runner_compara.py:579`, `bin/codex_pergunta.sh:896`, `bin/tests/test_codex_pergunta.sh:1228`, `app/docs/RELATO.md:550`, `app/docs/RELATO.md:8947`.
- **Censo da árvore.** `rg` encontrou **69 linhas** com `--encadeia` em **8 arquivos**. São **19** no wrapper e na ACORDA, **23** em selos, com **16 pontos explícitos de chamada**, e **27** em documentação, das quais **22** no RELATO. O total de invocações reais [nao verificado]. `bin/codex_pergunta.sh:117`, `bin/acorda.py:12`, `bin/tests/test_acorda.sh:813`, `bin/tests/test_codex_pergunta.sh:1204`, `bin/tests/test_codex_n_vagas.sh:1243`, `app/docs/PROMPTS.md:3546`, `app/docs/BACKLOG.md:2545`, `app/docs/RELATO.md:495`.

**Custo da fábrica.** O RELATO registra **276 turnos e 1,208% da cota** na janela de referência da 3b, das 18:09 às 19:48. Registra também dois exemplos de `rc 0` com RED lançado à mão após a cadeia deixar de armar, OS6 c19 e RAZAO c33. O `rc 0` é compatível com o contrato atual da porta. Na BO-PILULA, a porta armou e o recorte devolveu **`rc 71`** pela mensagem de commit deixada na cópia, defeito encaminhado à 3b. Horas perdidas atribuíveis aos dois bloqueios da r5 [nao verificado]. `app/docs/RELATO.md:5889`, `app/docs/RELATO.md:513`, `app/docs/RELATO.md:535`, `app/docs/RELATO.md:8947`, `bin/codex_pergunta.sh:1185`.

**DECIDIDO PELA LEI PARADA 3(c), ENTRADA-DE-OBRA e MENOS-E-MAIS: reduzir | contestavel.** O placar informado passou de **0 para 2** no mesmo `onde:` em r4 e r5. Aplicando o corte de `x_1` ao efeito direto de **0 colabs e 0 minutos por competência**, a saída é um aviso interno com os dois achados, a fatia 3 guardada em cópia e o retorno às fatias 1 e 3b. A troca do wrapper exige aval novo do Ronald. `bin/codex_runner_compara.py:604`, `bin/codex_runner_compara.py:74`, `x_1_aval.txt:1`, `CLAUDE.md:175`, `CLAUDE.md:212`, `CLAUDE.md:233`, `app/docs/CORTES.md:689`.

- **Continuar** com r6 compraria o teste de cadeia válida e a paridade no caminho do anexo. Perde-se a próxima volta de construção e verificação que poderia ir para as fatias 1 e 3b. `bin/codex_runner_compara.py:74`, `app/docs/CORTES.md:689`.
- **Reduzir** adia essas duas provas e a migração para o runner único. Guarda-se o trabalho da cópia e prioriza-se a automação sobre a porta que já arma cadeias, incluindo o defeito observado na BO-PILULA. `bin/codex_runner_compara.py:74`, `app/docs/BACKLOG.md:2962`, `app/docs/RELATO.md:8947`.
- **Redesenhar** perde a continuidade com a matriz atual. Teria de demonstrar de novo os contratos de stdin, retorno e armação que o Bash e os selos já exercitam. `bin/codex_runner_compara.py:579`, `bin/codex_pergunta.sh:896`, `bin/codex_pergunta.sh:1185`, `bin/tests/test_codex_pergunta.sh:1202`.

A leitura foi só em cópia. A identidade Git da árvore, os dois arquivos Python citados e a execução integral da matriz e do RED da r5 no hash pedido ficaram [nao verificado].

## 17/12 15:39 · sessao 73864ee2ca0a · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/ponto/motor_calculo_v2.py:3072

## 1. Já faz?

| Caso | O que a main faz |
|---|---|
| **Controles 1–6, 8, 9 e 11** | O aval de 11/12 registra paridade na main. Os valores individuais e a repetição nesta cópia estão [nao verificado]. [app/docs/PROMPTS.md:3756] |
| **Pausa batida em par longo** | Já recorta a pausa reconhecida à janela efetiva, desconta o gozo e consegue indenizar `60/20 → 40` e `60/45 → 15` em 12x36 e Comercial, nas duas flags, quando o par passa pelos gatilhos desses ramos. O noturno também consome a janela reconhecida. [app/ponto/motor_calculo_v2.py:1090] [app/ponto/motor_calculo_v2.py:3061] [app/ponto/motor_calculo_v2.py:3525] |
| **Caso 12, pré-assinalada com flag `False`** | Erra. O juiz expõe o cadastro e a flag, mas o motor indeniza pelo mínimo e pelo gozo batido. Sem batida, falta o desconto da duração ou da interseção da janela fixa. Há controle da main que espera `I=60` no par de 12 h. A falha chega à lavra e ao mensal. [app/ponto/juiz_batida.py:389] [app/ponto/juiz_batida.py:433] [app/ponto/motor_calculo_v2.py:925] [app/ponto/motor_calculo_v2.py:3072] [app/ponto/tests/test_he_intra_dobrada.py:77] [app/ponto/services/dia_pago.py:210] [app/ponto/services/fechamento.py:1244] |
| **Pausa do dia, par curto e batida a menor** | O vínculo já lê as pausas do DNA. O motor ainda parte do cadastro nominal e o leitor nominal pode cair no template para override unitário ou falha. No 12x36, um par de 330 min pode conservar os 330 mesmo com 60 min de pausa reconhecida. Com ajuste aplicável, `30/20 → 10` pode virar `40`. `60/50 → 10` pode virar `0` pelo corte de 10 min. [app/escala/models.py:1305] [app/ponto/juiz_batida.py:165] [app/ponto/motor_calculo_v2.py:935] [app/ponto/motor_calculo_v2.py:2077] [app/ponto/motor_calculo_v2.py:3068] [app/ponto/motor_calculo_v2.py:69] [app/docs/LEIS.md:80] |
| **Caso 14, intervalo** | Erra quando recebe um par efetivo de 540 min, previsto de 240 e cadastro de zero. A main só usa a duração efetiva em lugar do previsto quando o previsto é vazio. O controle cobra **60 min devidos** e **zero indenizado** na hipótese `False` do contrato. A apuração de um período aberto retorna antes da valoração. [app/docs/BACKLOG.md:2900] [app/escala/models.py:6] [app/ponto/motor_calculo_v2.py:2077] [app/ponto/motor_calculo_v2.py:3044] |
| **Caso 15, destinatário do déficit** | Erra no Partido quando calcula um déficit por vão e credita cada sucessor. O contrato pede `I=0/0/30` para os blocos `240/105/135`, com 60 devidos e 30 gozados. A atribuição e o total são duas medidas: se sair `0/45/45`, há déficit fora do portador e também 60 min a mais na rubrica. A saída da fixture histórica nesta cópia está [nao verificado]. [app/docs/LEIS.md:154] [app/ponto/motor_calculo_v2.py:3253] |
| **Noturno, dobra e troca de vínculo** | A main já desconta do noturno a janela batida recebida. O controle sem batida mantém `420` onde o contrato com janela pré-assinalada pede `360`. Uma dobra pode ter HE100 coincidente e ainda carregar I indevida. O calculador já escolhe o vínculo por dia, mas ainda deriva I pela sua própria régua de mínimo e gozo. [app/ponto/tests/test_noturno_desconta_intervalo.py:50] [app/ponto/motor_calculo_v2.py:1994] [app/ponto/calculador/alimentacao.py:492] [app/ponto/calculador/regras.py:850] |

O recorte mede a valoração da pausa que chega pela porta atual. Órfã do caso 7, cauda do caso 10, fecho/C9 do caso 14, tolerância do caso 13 e HE por jornada têm encaminhamento próprio. O `540/0/540` é controle separado da virada de vínculo. A candidata c53 foi referência dos cenários. Sua execução está [nao verificado]. [app/docs/PROMPTS.md:3756] [app/docs/PROMPTS.md:3916] [app/docs/BACKLOG.md:2900] [app/ponto/tests/test_ramo2_heranca_vao.py:437]

## 2. Quanto afeta? Sonda para o shell do tenant

O dado histórico é **B1: 207 jornadas, 74 colabs** e **B2: 93 jornadas, 43 colabs**. A interseção, a união da obra revista, os minutos por competência e o dinheiro errado no TXT vigente estão [nao verificado]. A sonda usa as empresas **2, 3 e 4**, o corte de cada empresa e o universo do fechamento. [app/docs/BACKLOG.md:2900] [app/ponto/services/fechamento.py:505] [app/ponto/services/fechamento.py:832]

| Classe | O que os minutos significam |
|---|---|
| `a_I_false` | I publicada pela main em jornada com declaração de pausa, sem pausa batida reconhecida e com flag `False`. **Rubrica de dinheiro.** [app/docs/LEIS.md:79] [app/folha/export.py:462] | [nao verificado]
| `b_desconto_pre` | Desconto esperado do cadastro menos desconto publicado. Muda trabalhadas e pode mover dinheiro em noturno ou HE/dobra. `d_noturno_com_posicao` quantifica o efeito direto no relógio pela função do motor. Duração sem posição fica sem delta de noturno atribuído. [app/docs/LEIS.md:82] [app/ponto/motor_calculo_v2.py:1090] [app/ponto/motor_calculo_v2.py:1994] | [nao verificado]
| `c_portador` | I publicada fora do período após o último vão reconhecido. **Exibição por período** quando o total e os consumidores monetários ficam iguais. `c_portador_com_dobra_ou_ft` assinala as jornadas que exigem conferir HE100/noturno. A diferença no total de I aparece em `d_valor_I` ou em `a_I_false`. [app/docs/LEIS.md:154] [app/ponto/motor_calculo_v2.py:1994] [app/ponto/calculador/regras.py:398] | [nao verificado]
| `d_*` e `p_*` | `d_valor_I` mede diferença na rubrica. `d_desconto_batido` mede pausa reconhecida dentro do par que a main descontou a menor. `d_piso_par` mede diferença no devido, com efeito monetário quando também muda I. `p_*` indica condição que pede conferência, como ajuste de 30 min, fonte do dia indisponível ou geometria sem valoração. [app/docs/LEIS.md:80] [app/ponto/motor_calculo_v2.py:2077] [app/ponto/motor_calculo_v2.py:3068] [app/ponto/motor_calculo_v2.py:3530] |

O bloco chama o cálculo real em memória e observa os argumentos e os períodos que ele já produziu. Para a resposta do contrato que falta na main, lê as janelas pelo vínculo e pelo DNA, a duração por `intervalo_cadastrado(..., cadastro=True)` e a flag no tipo do vínculo daquele dia. O esperado aplica apenas o contrato da pausa sobre esses dados. O cadastro de 30 min, sozinho, deixa a validade do ajuste [nao verificado]. O DNA lido na cópia congela marcos e modo. A flag e o número da duração vêm do cadastro associado em leitura. [app/ponto/services/fechamento.py:627] [app/ponto/services/fechamento.py:965] [app/escala/alimentacao.py:240] [app/escala/models.py:1305] [app/ponto/juiz_batida.py:136] [app/ponto/management/commands/gerar_celulas.py:89] [app/docs/LEIS.md:80]

O relatório traz `txt_vigente` por empresa e estratifica cada classe por entrega. `I_errada_foto_conciliada` exige que a linha vigente, o mensal gravado e os dias lavrados conciliem com a base recalculada e que o devido medido mude a rubrica. O TXT agrega por matrícula e rubrica, então essa prova é mensal. Divergência sem conciliação e falta de prova para outras rubricas seguem [nao verificado]. [app/folha/export.py:224] [app/folha/export.py:462] [app/folha/export.py:668] [app/folha/export.py:841] [app/ponto/models.py:318]

```python
exec(r"""
import sys
bytecode_anterior = sys.dont_write_bytecode
sys.dont_write_bytecode = True

import json
import logging
import os
import signal
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import datetime
from unittest.mock import patch

from django.db import connection, transaction
from colaboradores.models import Colaborador, Empresa
from escala.alimentacao import vinculo_do_dia
from escala.models import piso_intervalo_art71
from folha.export import (
    _rubricas_map, competencia_entregue, montar_linha_10, partes_da_linha,
)
from ponto.juiz_batida import intervalo_cadastrado
from ponto.management.commands.gerar_celulas import montar_lampadas
from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import MotorBase, localizar
from ponto.services import fechamento as fech
from ponto.turnos import intervalos_do_turno, pausas_abaixo_do_piso

ANO, MESES, EMPRESAS = 2026, (9, 10, 11), (2, 3, 4)
LOTE, EPS = 24, 0.001
RECORTE = MotorBase._intervalos_na_janela
MINUTOS = MotorBase._intra_real
APURAR = fech.apurar_por_fatia
CLASSES = (
    "a_I_false", "b_desconto_pre", "c_portador",
    "c_portador_com_dobra_ou_ft", "d_valor_I", "d_piso_par",
    "d_desconto_batido", "d_noturno_com_posicao",
    "p_ajuste_30", "p_cadastro_nominal_difere", "p_sem_declaracao",
    "p_abaixo_piso_juiz", "p_geometria", "p_sem_vinculo", "p_perfil",
)

class Limite(BaseException):
    pass

def parar(*_):
    raise Limite()

# app/ponto/services/fechamento.py:398,965 e app/ponto/motor_calculo_v2.py:2742
def observador(destino):
    def observar(colab, ini, fim, batidas, escalas, celulas, montar, **kw):
        partes = {}
        with ExitStack() as pilha:
            def montar_observado(*args, **kwargs):
                motor = montar(*args, **kwargs)
                calcular = motor.calcular_periodo

                def observar_par(entrada, saida, intervalos=(), **kwargs):
                    p = calcular(entrada, saida, intervalos, **kwargs)
                    partes[id(p)] = (p, motor, tuple(intervalos or ()))
                    return p

                pilha.enter_context(patch.object(motor, "calcular_periodo", observar_par))
                return motor

            ap = APURAR(colab, ini, fim, batidas, escalas, celulas, montar_observado, **kw)
        destino[colab.pk] = colab, ini, fim, escalas, celulas, ap.resultado, partes
        return ap
    return observar

# app/escala/models.py:1305 e app/ponto/juiz_batida.py:136
def cadastro(ec, dia, celulas):
    tipo = ec.tipo_escala
    cel = celulas.get((ec.colaborador_id, dia))
    pausas = ec.pausas_do_dia(dia, celulas=celulas)
    livre = ((cel.dna or {}).get("intervalo_livre") if cel is not None
             else tipo._intervalo_livre())
    duracao = not pausas and livre is True
    minutos, _ = intervalo_cadastrado(
        tipo, cadastro=True, pausas=None if duracao else pausas,
    )
    janelas = ()
    if pausas:
        hi, hf, _, _ = ec.marcos_do_dia(dia, celulas=celulas)
        marcos = montar_lampadas(dia, hi, hf, pausas=pausas)
        if not marcos:
            raise ValueError("marcos_da_pausa")
        instantes = [localizar(datetime.fromisoformat(m["instante"])) for m in marcos[1:-1]]
        janelas = tuple(zip(instantes[::2], instantes[1::2]))
    return minutos, janelas, duracao, tipo.intervalo_indenizavel

# app/ponto/turnos.py:485,530 e app/ponto/motor_calculo_v2.py:2656
def vaos_do_motor(motor):
    bons, curtos = set(), set()
    for turno in motor._turnos_juiz_calc:
        bons.update((localizar(a), localizar(z)) for a, z in intervalos_do_turno(turno))
        curtos.update((localizar(a), localizar(z)) for a, z in pausas_abaixo_do_piso(turno))
    return bons, curtos

def medir(captura):
    col, ini, fim, escalas, celulas, resultado, partes = captura
    grupos, atuais, devidos, linhas = defaultdict(list), {}, {}, []
    ft = {id(p) for p in resultado.periodos_ft}
    juizes = {}
    for p in resultado.periodos + resultado.periodos_ft:
        dia = resultado.dia_da_jornada[id(p)]
        if ini <= dia <= fim:
            grupos[dia].append(p)

    for dia, grupo in sorted(grupos.items()):
        ps = sorted(grupo, key=lambda p: p.entrada)
        i = atuais[dia] = sum(float(p.minutos_intrajornada_indenizada or 0) for p in ps)
        devidos[dia] = None

        def anotar(classe, minutos=None):
            linhas.append((classe, dia, minutos))

        if any(p.saida is None or p.efetivo_entrada is None or p.efetivo_saida is None
               or p.efetivo_saida <= p.efetivo_entrada for p in ps):
            anotar("p_geometria")
            continue
        if any(p.efetivo_saida > q.efetivo_entrada for p, q in zip(ps, ps[1:])):
            anotar("p_geometria")
            continue
        ec = vinculo_do_dia(col.pk, dia, escalas, celulas=celulas)
        if ec is None or ec.tipo_escala is None:
            anotar("p_sem_vinculo")
            continue

        cad, janela, duracao, indenizavel = cadastro(ec, dia, celulas)
        ms = [partes[id(p)][1] for p in ps]
        brutos = internos = gozo = noturno_delta = 0.0
        portadores, bons, curtos = [], set(), set()
        tem_batida = False
        for p, m in zip(ps, ms):
            if m not in juizes:
                juizes[m] = vaos_do_motor(m)
            bons.update(juizes[m][0])
            curtos.update(juizes[m][1])
            e, s = p.efetivo_entrada, p.efetivo_saida
            base = p.saida_da_base_da_he or s
            brutos += (base - e).total_seconds() / 60
            internos += MINUTOS(p.intervalos_do_motor)
            dentro_base = RECORTE(e, base, p.intervalos_do_motor)
            gozo += MINUTOS(dentro_base)
            portadores.extend((z, p) for _, z in dentro_base)
            tem_batida |= bool(partes[id(p)][2])

        gaps = {(p.saida, q.entrada): q for p, q in zip(ps, ps[1:])}
        for vao in gaps.keys() & bons:
            gozo += MINUTOS((vao,))
            portadores.append((vao[1], gaps[vao]))
            tem_batida = True

        cortados = {v for v in curtos if v in gaps or
                     any(p.entrada <= v[0] < v[1] <= p.saida for p in ps)}
        if cortados:
            anotar("p_abaixo_piso_juiz", MINUTOS(cortados))

        desconto = sum(float(p.intra_descontada or 0) for p in ps)
        pre = not indenizavel and cad > 0 and not tem_batida and not cortados
        if pre:
            if i > EPS:
                anotar("a_I_false", i)
            # L-032: duração uma vez no dia, ou interseção das janelas posicionadas.
            d = 0.0
            for p, m in zip(ps, ms):
                e, s = p.efetivo_entrada, p.efetivo_saida
                recorte = RECORTE(e, s, janela)
                d += MINUTOS(recorte)
                if recorte:
                    relogio, _ = m.calcular_noturnas(e, s, recorte)
                    noturno_delta += relogio - p.minutos_noturnos_relogio
            if duracao:
                d = min(cad, sum((p.efetivo_saida - p.efetivo_entrada).total_seconds() / 60
                                 for p in ps))
            if abs(d - desconto) > EPS:
                anotar("b_desconto_pre", d - desconto)
            if abs(noturno_delta) > EPS:
                anotar("d_noturno_com_posicao", noturno_delta)
        elif internos - desconto > EPS:
            anotar("d_desconto_batido", internos - desconto)

        m = ms[0]
        previsto = m._previsto_do_dia(dia) or 0
        piso = piso_intervalo_art71(max(previsto, brutos))
        nominal = m.intrajornada_cadastrada
        if (tem_batida or pre or indenizavel) and cad != nominal:
            anotar("p_cadastro_nominal_difere", cad - nominal)

        # app/docs/LEIS.md:79,80,154. O piso vem da função dona.
        # O saldo diário abaixo é o gabarito do contrato, em cima do gozo entregue.
        if any(x._intra_do_perfil is not None for x in ms):
            anotar("p_perfil")
        elif pre:
            devidos[dia] = 0.0
        elif cortados or (tem_batida and not portadores):
            pass  # A valoração desta geometria fica indeterminada.
        elif not tem_batida and not indenizavel and piso:
            anotar("p_sem_declaracao")
        elif cad == 30 and piso > 30:
            anotar("p_ajuste_30", max(0.0, cad - gozo) - i)
        else:
            devidos[dia] = max(0.0, max(cad, piso) - gozo)

        if len(ps) == 1 and previsto and cad != 30:
            devido_main = m._intra_minima(ps[0].efetivo_entrada, brutos)
            if piso > max(cad, devido_main):
                anotar("d_piso_par", piso - devido_main)

        esperado = devidos[dia]
        if esperado is not None and abs(esperado - i) > EPS and not (pre and i > EPS):
            anotar("d_valor_I", esperado - i)
        if esperado is not None and esperado > EPS and portadores and len(ps) > 1:
            portador = max(portadores, key=lambda item: item[0])[1]
            fora = sum(p.minutos_intrajornada_indenizada for p in ps if p is not portador)
            if fora > EPS:
                anotar("c_portador", fora)
                if any(id(p) in ft or p.hora_extra_100 or p.minutos_extra_100_feriado
                       for p in ps):
                    anotar("c_portador_com_dobra_ou_ft", fora)
    return linhas, atuais, devidos

def matricula(codigo):
    return (codigo or "").strip().zfill(10)

# app/folha/export.py:224,668,841,1109
def ler_txt(empresa, mes):
    reg = competencia_entregue(empresa.pk, mes, ANO, registro=True)
    rubricas = _rubricas_map(empresa) if reg else {}
    rub = rubricas.get("intrajornada_diurna")
    codigo = str(rub.codigo_fopag).zfill(4) if rub else None
    valido = bool(rub and rub.tipo == "horas" and sum(
        str(r.codigo_fopag).zfill(4) == codigo for r in rubricas.values()
    ) == 1)
    valores, presentes = Counter(), set()
    comp = f"{ANO}{mes:02d}"
    for linha in reg.conteudo.splitlines() if reg else ():
        lida = partes_da_linha(linha)
        if lida is None:
            valido = False
        elif lida["reg"] == "10":
            if lida["competencia"] != comp:
                valido = False
                continue
            chave = lida["matricula"]
            presentes.add(chave)
            if lida["rubrica"] == codigo:
                valores[chave] += lida["valor"]
    return reg, valido, comp, codigo, presentes, valores

def conferir_foto(txt, col, codigos, atual, devido, mensal, gravado, dias):
    reg, valido, comp, rub, presentes, valores = txt
    if not reg:
        return "sem_txt_vigente", None
    mat = matricula(col.codigo_dominio)
    if mat not in presentes:
        return "sem_linha_colab_no_txt", None
    if not valido or codigos[mat] != 1 or None in devido.values():
        return "I_nao_verificada", None

    def em_txt(horas):
        linha = montar_linha_10(mat, comp, rub, "horas", horas, 0)
        return partes_da_linha(linha)["valor"]

    hoje = em_txt(mensal)
    alvo = em_txt(round(sum(devido.values()) / 60, 2))
    foto = valores[mat]
    if foto == alvo:
        return "I_txt_igual_devido_medido", 0.0
    if (gravado is not None and em_txt(gravado) == hoje == foto
            and em_txt(round(sum(atual.values()) / 60, 2)) == hoje
            and set(devido) <= dias.keys()
            and all(em_txt(h) == em_txt(atual.get(d, 0.0) / 60) for d, h in dias.items())):
        return "I_errada_foto_conciliada", (alvo - foto) * 0.6
    return "I_txt_diverge_sem_conciliacao", None

def acumular(baldes, chave, pk, dia, minutos):
    cel = baldes.setdefault(chave, [set(), set(), 0.0, 0.0, 0])
    cel[0].add((pk, dia))
    cel[1].add(pk)
    if minutos is None:
        cel[4] += 1
    else:
        cel[2] += minutos
        cel[3] += abs(minutos)

def rodar_lote(mes, emp, ids, txt, codigos, rel):
    capturas = {}
    try:
        with transaction.atomic(), patch.object(fech, "apurar_por_fatia", observador(capturas)):
            base = fech.recalcular_fechamento_mes(
                mes, ANO, empresa_id=emp, colaborador_ids=ids, somente_leitura=True,
                calcular_devido=True, lavrar_dias_pagos=False, retornar_objeto=True,
                propagar_falha=True,
            )
            gravados = dict(FechamentoMensal.objects.filter(
                mes=mes, ano=ANO, colaborador_id__in=ids
            ).values_list("colaborador_id", "horas_intra_indenizada"))
            dp = defaultdict(dict)
            for pk, dia, horas in DiaPago.objects.filter(
                mes=mes, ano=ANO, colaborador_id__in=ids, versao="motor"
            ).values_list("colaborador_id", "data", "horas_intra_indenizada"):
                dp[pk][dia] = dp[pk].get(dia, 0.0) + horas
    except Exception as erro:
        if len(ids) == 1:
            rel["erros"][ids[0]] = "recalculo_" + type(erro).__name__
        else:
  

[truncado em 20000 de 27699 caracteres]

## 17/12 15:37 · sessao aff9027f3326 · O317 · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/ponto/portas/regen_exportada.py:274

## 1. Já faz duas lavras?

**Sim, há dois caminhos para lavrar o mesmo par colaborador–competência.** O lote planta pela porta oficial. A batida nova agenda o mensal dos dias julgados no `on_commit`. Se o par é de competência entregue e o lote registra plantio, a REGEN chama o mesmo recalculador dentro da transação. Quando um dia julgado cai na competência da REGEN e ambos os caminhos passam pelas cercas, o callback volta ao mesmo escritor após o commit. Uma célula alterada pela REGEN pode ainda originar outro pedido, inclusive durável. A cadeia está na cópia fornecida. A identidade da ref `main` está [nao verificado]. `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:526` · `app/chamados/services/materializacao.py:1703` · `app/ponto/registro_batida.py:223` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/regen_exportada.py:269` · `app/ponto/services/fechamento.py:2195` · `app/ponto/services/fechamento.py:2216` · `app/ponto/portas/celula.py:279` · `app/ponto/portas/celula.py:411`

| Superfície | O que a segunda passagem pode fazer |
|---|---|
| Mensal | Recalcula e **sobrescreve** as cifras, além de atualizar os carimbos. Com os mesmos insumos, repete a conta. O callback pós-commit relê o estado, de modo que igualdade das cifras em todo ato não está provada. Mudança efetiva atribuível à segunda passagem [nao verificado]. `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:2188` |
| `DiaPago motor` | Apaga e recria o conjunto da mesma chave, inclusive a linha de ajuste. Há duas escritas possíveis sobre o mesmo conjunto, sem acúmulo de duas diárias pela lavra. A REGEN também aplica o retrato de grade depois da sua lavra. Igualdade dos valores finais das diárias [nao verificado]. `app/ponto/services/fechamento.py:1425` · `app/ponto/services/dia_pago.py:389` · `app/ponto/services/dia_pago.py:393` · `app/ponto/portas/regen_exportada.py:283` |
| Pauta e aviso ao DP | O lote publica ou reaproveita a própria Pauta, com movimento ou sem movimento. O recálculo por evento pode publicar outra Pauta **se detectar nova diferença nas cifras gravadas**. Sem diferença, sai antes de publicar. A escrita de Pauta atualiza o contador do destinatário. Duplicação efetiva de Pauta ou de notificação [nao verificado]. `app/chamados/services/passivo_validado.py:184` · `app/chamados/services/passivo_validado.py:282` · `app/chamados/services/passivo_validado.py:538` · `app/ponto/services/fechamento.py:613` · `app/ponto/services/fechamento.py:1159` · `app/ponto/services/fechamento.py:1522` · `app/pautas/services.py:203` |

**Custo de referência:** o próprio código registra **122 ms no p50 e 243 ms no p95 por colaborador**, em 12 amostras da competência 09. Isso dá aproximadamente **0,0020 e 0,0041 minuto** por recálculo nessa amostra. O custo da segunda lavra da O317, por competência e com escrita, está [nao verificado]. `app/ponto/registro_batida.py:242`

## 2. Quanto afeta e sonda

O recorte histórico tem **121 perguntas em 64 mensais entregues expostos se o passivo for aplicado**. Os **735** em exportadas e os **381 plantios / 638 recusas em 1.019** são medidas de outro recorte. Colaboradores distintos afetados pela B1 hoje, pares com segunda lavra consumada e minutos de folha errados atribuíveis à B1 estão [nao verificado]. `app/docs/RELATO.md:27` · `app/docs/BACKLOG.md:1808` · `app/docs/BACKLOG.md:3337`

Cole o bloco no shell Django do tenant `juliani`, já conectado como `leitor`, com `PYTHONDONTWRITEBYTECODE=1` desde a inicialização do shell. O bloco usa o `classificar` chamado por `reparar`, a admissão de dia do lote e as cercas existentes. Ele exige transação `READ ONLY` e emite JSON com contagens, competências e IDs internos. O comando de gestão grava arquivo até no dry. Execução do bloco no tenant [nao verificado]. `bin/sonda_leitura.sh:228` · `bin/sonda_leitura.sh:235` · `app/chamados/services/passivo_validado.py:354` · `app/chamados/services/passivo_validado.py:371` · `app/chamados/management/commands/materializar_passivo_validado.py:113`

`pauta` é o encaminhamento ao DP das duas classes fora do plantio. `pauta_se_regen_ok` é um subconjunto de `exportada` e conta a rota que pode criar ou reaproveitar Pauta após plantio e REGEN. `recusada` conta os vetos detectáveis na leitura. `dupla_lavra_exposta` conta pares entregues, fora da GUARDA, no universo mensal e com ao menos um slot sem impedimento de nova batida na prévia. A confirmação depende do plantio sob trava, da geometria e do commit. A cronometragem mede uma derivação em leitura por par exposto sobre o retrato atual. O tempo efetivo com escrita vem como `null`. `app/docs/BACKLOG.md:1808` · `app/chamados/services/passivo_validado.py:59` · `app/chamados/services/passivo_validado.py:414` · `app/chamados/services/passivo_validado.py:439` · `app/chamados/services/passivo_validado.py:526` · `app/chamados/services/passivo_validado.py:626` · `app/ponto/services/fechamento.py:647` · `app/ponto/services/fechamento.py:1875`

```python
import io
import json
import logging
import sys
from collections import defaultdict
from contextlib import redirect_stderr, redirect_stdout
from functools import lru_cache
from time import perf_counter

sys.dont_write_bytecode = True


def sondar():
    from django.db import connection, transaction
    from django.utils import timezone

    from chamados.juizes import _dia_de_turno_da_pergunta, pergunta_respondida
    from chamados.models import DecisaoPergunta
    from chamados.services import materializacao as mat
    from chamados.services import passivo_validado as lote
    from folha.export import competencia_entregue
    from ponto.janelas import competencia_fechada
    from ponto.registro_batida import colisoes_tipo_oposto
    from ponto.services import fechamento as mensal

    destinos = ("aberta", "exportada", "pauta", "recusada")
    por_comp = defaultdict(lambda: defaultdict(set))
    geral = defaultdict(set)
    expostos = defaultdict(set)
    minutos = defaultdict(float)
    medidos = defaultdict(int)
    entrega = lru_cache(None)(competencia_entregue)

    @lru_cache(None)
    def no_mensal(empresa_id, colab_id, mes, ano):
        return mensal.universo_da_competencia(mes, ano, empresa_id).filter(pk=colab_id).exists()

    def contar(comp, destino, p, c):
        item = (p.pk, c.empresa_id, c.pk, comp)
        por_comp[comp][destino].add(item)
        geral[destino].add(item)

    def totais(itens):
        return {
            "perguntas": len({pid for pid, _, _, _ in itens}),
            "colabs": len({cid for _, _, cid, _ in itens}),
            "competencias": len({comp for _, _, _, comp in itens if comp is not None}),
            "pares_com_competencia": len({
                (eid, cid, comp) for _, eid, cid, comp in itens if comp is not None
            }),
        }

    def resumo(baldes):
        out = {d: totais(baldes.get(d, set())) for d in destinos}
        out["pendentes"] = totais(set().union(*(baldes.get(d, set()) for d in destinos)))
        out["pauta_se_regen_ok"] = totais(baldes.get("pauta_se_regen_ok", set()))
        return out

    with transaction.atomic(durable=True):
        with connection.cursor() as cur:
            cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cur.execute(
                "SELECT current_user, current_database(), current_schema(), "
                "current_setting('transaction_read_only')"
            )
            if cur.fetchone() != ("leitor", "saas_hasner", "juliani", "on"):
                raise RuntimeError("envelope divergente")

        agora = timezone.now()
        for p, classe, slot in lote.classificar(com_slot=True):
            if classe == lote.CLASSE_COM_REGISTRO:
                continue

            c = p.disputa.colaborador
            ts = slot.ts if slot is not None else None
            ancora = mat._dia_do_plantio(p, ts)
            if classe in lote.FORA_DO_ESCOPO:
                comp = lote._competencia(ancora, c.empresa) if ancora else None
                contar(comp, "pauta", p, c)
                continue

            dia, veto = lote._dia_admitido_no_lote(p, ancora, slot)
            if veto or dia is None:
                contar(None, "recusada", p, c)
                continue
            comp = mes, ano = lote._competencia(dia, c.empresa)

            if (mat._k6_que_barra(c, (p,)) or mat._data_em_disputa(p)
                    or not pergunta_respondida(DecisaoPergunta.composta(p))):
                contar(comp, "recusada", p, c)
                continue

            existente, retratada = mat._batidas_na_janela_do_plantio(c, ts, slot.tipo)
            slot_livre = existente is None and not retratada
            dia_turno = _dia_de_turno_da_pergunta(p) if p.tipo_resposta == "hora" else None
            if slot_livre and competencia_fechada(c, ts, data_turno=dia_turno):
                contar(comp, "recusada", p, c)
                continue

            entregue = entrega(c.empresa_id, mes, ano)
            contar(comp, "exportada" if entregue else "aberta", p, c)
            if not entregue:
                continue
            contar(comp, "pauta_se_regen_ok", p, c)
            if not slot_livre or comp in mensal.GUARDA_COMPETENCIA:
                continue
            _, opostas = colisoes_tipo_oposto(c, ts, slot.tipo, com_batidas=True)
            if not opostas and no_mensal(c.empresa_id, c.pk, mes, ano):
                expostos[comp].add((c.empresa_id, c.pk))

        for (mes, ano), pares in sorted(expostos.items()):
            for eid, cid in sorted(pares):
                inicio = perf_counter()
                leitura = mensal.recalcular_fechamento_mes(
                    mes, ano, empresa_id=eid, colaborador_ids=[cid],
                    somente_leitura=True, propagar_falha=True, agora=agora,
                )
                minutos[mes, ano] += (perf_counter() - inicio) / 60
                medidos[mes, ano] += int(cid in leitura)

    detalhes = {}
    comps = sorted(por_comp, key=lambda comp: (comp is None, comp or (0, 0)))
    for comp in comps:
        chave = f"{comp[1]:04d}-{comp[0]:02d}" if comp else "sem_competencia"
        pares = expostos.get(comp, set())
        detalhes[chave] = {
            **resumo(por_comp[comp]),
            "dupla_lavra_exposta": {
                "pares": len(pares),
                "colabs": len({cid for _, cid in pares}),
                "ids_empresa_colab": sorted(pares),
            },
            "pares_com_motor_lido": medidos.get(comp, 0),
            "minutos_motor_em_leitura": round(minutos.get(comp, 0), 6),
        }

    return {
        "total": resumo(geral),
        "por_competencia": detalhes,
        "pares_expostos": sum(map(len, expostos.values())),
        "colabs_expostos_distintos": len({cid for pares in expostos.values() for _, cid in pares}),
        "pares_dupla_lavra_confirmada": None,
        "minutos_lavra_extra_com_escrita": None,
        "minutos_de_folha_exportados_errados_pela_B1": None,
    }


nivel_anterior = logging.root.manager.disable
try:
    logging.disable(logging.CRITICAL)
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        resultado = sondar()
except Exception:
    print('{"sonda_incompleta":1}')
    raise SystemExit(1) from None
finally:
    logging.disable(nivel_anterior)

print(json.dumps(resultado, sort_keys=True))
```

## 3. A saída menor existe?

**O menor corte é na origem do despacho, por chave coberta pela REGEN.** Retirar a chamada da REGEN perde o recálculo que fornece o antes/depois à Pauta do ato e deixa de executar o retrato de grade. Retirar a chamada genérica da batida perde o mensal em competência livre e pode perder outra competência julgada. Retirar só o pedido da célula deixa vivo o callback da batida. A forma menor a provar é conservar a REGEN como dona da chave que ela efetivamente lavrou e omitir somente os pedidos redundantes daquela chave neste ato. `apos_julgar` já entrega os dias tocados. O retorno do escritor informa se lavrou, enquanto `regen['mudou']` informa se o hash mudou. `app/chamados/services/passivo_validado.py:526` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/regen_exportada.py:283` · `app/ponto/portas/regen_exportada.py:310` · `app/ponto/portas/celula.py:565` · `app/ponto/services/fechamento.py:652`

**Para a B1 medida até aqui, eu descartaria o `ContextVar` e o coordenador de `x_3`.** A candidata estende a deduplicação à competência livre e passa a capturar qualquer pedido do mesmo colaborador registrado dentro do contexto. Ao passar `apos_julgar`, também tira a regeneração da rota de pedido mensal durável quando há cobrança viva e redespacha os dias por callback. Essa troca de entrega merece prova própria, inclusive para a competência vizinha. A documentação da cópia pede a solução na origem e custo explícito para mecanismo novo. `app/ponto/services/fechamento.py:2145` · `app/ponto/services/fechamento.py:2211` · `app/ponto/portas/celula.py:279` · `app/ponto/portas/celula.py:405` · `CLAUDE.md:175` · `CLAUDE.md:233` · `x_3_diff_b1.patch` [nao verificado quanto à execução]

## 4. Vermelhos de `x_4`

| Casos | Diagnóstico |
|---|---|
| `c32_red_batida_serializa` | **Fixture AST.** Ela extrai `recalcular_por_evento` e injeta os globais à mão. A candidata passou a ler `_LAVRAS_DO_ATO` antes de agendar. `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:172` · `x_4_vermelhos.txt:19` |
| `reparar_none` e `_trabalhar_o_par_none` | **Fixture AST e assinatura.** O primeiro tem controle positivo que chega ao `with` novo, mas o loader seleciona funções e classes e não carrega o import do coordenador. `AtoDoPlantioMudou` aparece durante o tratamento da exceção. O segundo chama diretamente a função com a assinatura antiga e o `TypeError` vem antes da guarda de `hoje`. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:30` · `app/ponto/tests/test_cadastro_futuro_c5e.py:236` · `app/ponto/tests/test_cadastro_futuro_c5e.py:241` · `x_4_vermelhos.txt:31` |
| Razão sem banco, `agrupa`, `geracao_publica` e `lavra_isolada` | **Fixture AST.** Os três `NameError` batem com o mesmo global ausente no ambiente que extrai a função. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:74` · `x_4_vermelhos.txt:36` |
| Razão sem banco, `anotacao`, `retroativa_exportada`, `retroativa_trancada`, `entrada`, `regeneracao_frota`, `regeneracao_pos_commit` e `saida` | **Compatíveis com a mesma quebra da fixture.** O ambiente extrai a função e as portas capturam falhas de despacho. Isso pode deixar a fila vazia ou o gravado antigo. O nexo de cada assert sem traceback completo está [nao verificado]. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:80` · `app/ponto/registro_batida.py:244` · `app/ponto/portas/celula.py:556` · `x_4_vermelhos.txt:62` |
| Dia da batida, `overnight`, `faixa_anterior`, `primeira_entrada`, `outro_lado_do_corte` e `saida_com_dia_forte` | **Fixture AST.** O ambiente recria o lote e injeta módulos falsos. O import do coordenador fica fora da extração. `RegenRecusadaDoPar` aparece no tratamento em cascata. `app/chamados/tests/test_dia_batida_c1.py:67` · `app/chamados/tests/e4_apoio.py:52` · `x_4_vermelhos.txt:42` |
| C1 entregue, C4 rollback, C5 vizinha e C6 concorrência | **Fixture de integração Domínio.** A empresa de teste é criada sem integração. O comando, depois de `reparar`, tenta montar o TXT parcial dos pares exportados que mudaram e exige a integração. Esses quatro erros deixam as asserções de lavra sem veredito. `app/chamados/tests/test_o317_passivo_pela_porta.py:46` · `app/chamados/management/commands/materializar_passivo_validado.py:140` · `app/chamados/management/commands/materializar_passivo_validado.py:285` · `app/folha/export.py:23` · `x_4_vermelhos.txt:21` |
| C3 GUARDA | **Fixture com dado duplicado.** A preparação da candidata tenta inserir `DiaPago` e bate na unicidade de dia e versão. A origem da linha que já ocupava a chave está [nao verificado]. `app/ponto/models.py:392` · `x_4_vermelhos.txt:23` |
| C2 dois dias livres | **Falha na preparação da declaração.** O helper exige `declarada`; `indeterminado` é a saída da declaração quando falta ata no juízo. Qual dos dois dias falhou e por que faltou ata estão [nao verificado]. `app/chamados/tests/test_o317_passivo_pela_porta.py:129` · `app/chamados/services/declaracao_texto.py:348` · `x_4_vermelhos.txt:60` |
| Memória E4B, `mensal_da_celula_lavrado_sob_cerca` | **Fixture AST também exposta ao global ausente.** Ela extrai `recalcular_por_evento` sem o novo global e usa `Mock` para o escritor. A causa concreta de `1 dia(s) recusado(s)` e do `PicklingError` está [nao verificado]. `app/chamados/tests/test_e4b_c4v7_memoria.py:197` · `app/chamados/tests/test_e4b_c4v7_memoria.py:206` · `x_4_vermelhos.txt:57` |
| Linhas avulsas `RuntimeError`, `NameError` e `ImportError` | Há falha de recálculo injetada de propósito no E5 e há fixtures que substituem `django.db` por um objeto sem `IntegrityError`. A atribuição das linhas avulsas a testes individuais está [nao verificado]. `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:105` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:81` · `x_4_vermelhos.txt:1` |

## 5. Decisão pelo aval

**De 0 a 9 colaboradores distintos afetados, com zero dinheiro errado já exportado, reduzir a lista ao DP ou aviso. Com 10 ou mais, ou dinheiro errado já exportado, seguir o rito do laço.** Os 64 mensais históricos dão a exposição daquele recorte. A contagem atual de colaboradores e a condição de dinheiro exportado continuam [nao verificado]. `x_1_aval.txt:1` · `CLAUDE.md:214` · `CLAUDE.md:233` · `app/docs/RELATO.md:27`

**Recomendação agora: reduzir o trabalho à sonda, sem abrir outra volta da candidata.** Se o resultado satisfizer o limite inferior e confirmar zero dinheiro errado já exportado, a saída é lista ou aviso. Se cruzar o limite, minha recomendação para o laço é **redesenhar na origem**, com prova de uma lavra efetiva após o commit e preservação dos efeitos da competência vizinha. `x_1_aval.txt:1` · `CLAUDE.md:175` · `CLAUDE.md:235` · `app/docs/BACKLOG.md:1808` · `app/ponto/portas/celula.py:1387`

## 17/12 15:35 · sessao 4738a84c392e · ENTRADA-DE-OBRA-1112-1620 · leitura · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a reducao automatica do item (2) e aguardar o pouso do wrapper para a escrita | onde: CLAUDE.md:162–170,303–305 [nao verificado]

**1. Citações e limite.** A linha 214 está no item (c) e traz o gatilho LACO-SUITE. A decisão entre continuar, reduzir ou redesenhar está nas linhas 215–216. A linha 233 abre a ENTRADA-DE-OBRA. A pergunta 2 está nas linhas 235–236 e pede **colabs e dias medidos**. O aval acrescenta minutos por competência, com medição pela função real. O limiar numérico coincide, mas a condição viva é **abaixo de 10 colabs e sem dinheiro errado já exportado**. A saída escrita na pergunta 2 é correção de cadastro ou lista ao DP. O aviso aparece nas perguntas 1 e 3. (CLAUDE.md:205–218,233–238,29–30; anexo x_1_aval.txt:1) [nao verificado]

**2. O que o limite pode reduzir.**

- **Dinheiro errado em competência ABERTA.** Se o achado prova que a volta grava dinheiro errado, bloqueia o pouso mesmo com um colab. A cura segue DINHEIRO item 1 e, quando couber, ESPELHO-ONLINE. Nesse rito, a lista ao DP registra o efeito da correção. Tocar o gravado de exportada ou praticar outro ato da PARADA 2 exige `!` literal. Medir para decidir o laço preserva o rito do apply. (CLAUDE.md:162–172,189–192; .claude/skills/dinheiro-e-exportacao/SKILL.md:18–39)
- **Regressão criada pela obra.** Bloqueia, assim como bug provado no caminho e entrega obrigatória ou PRONTO pendente. CADASTRO e BATIDA vão à lista do admin pela L-099. Só saldo elegível de ESTRUTURA vira fatia. MENOS-E-MAIS já manda usar trava na origem e aviso simples quando isso resolve. (CLAUDE.md:24–25,162–180; app/docs/LEIS.md:124,159; .claude/skills/cura-e-selos/SKILL.md:42–51)
- **Código já pousado.** A redução pode decidir o saldo da obra. Defeito na `main` segue pelo dono e pela prova na porta real. O encerramento da candidata da PAR deixou os defeitos já pousados com suas donas ou em obra própria. Apagar ou voltar ao HEAD arquivo usado em produção exige `!`. (CLAUDE.md:165–170,189–192; app/docs/CORTES.md:690,694)
- **Medição, LACO-SUITE e B3.** AKITA 8 exige a função real e o universo da medida. AKITA 9 exige `PAROU` com o número quando a condição literal falha. LACO-SUITE mantém o disparo pelos mesmos testes falhando na inteira em duas voltas seguidas. O B3 continua segurando o merge de mão única até uma liberação da PARADA 4. (CLAUDE.md:29–32,211–226; .claude/skills/paradas-e-avais/SKILL.md:19–34)

A lacuna que o aval preenche é **quando medir impacto no laço e quando fazer isso na primeira colheita de uma obra antiga sem ENTRADA**. Dinheiro, regressão e código pousado já têm destino. Como aplicar a régua de colabs e minutos a um laço de instrumento sem esse universo fica **[nao verificado]**. A redução automática, lida como dispensa dos bloqueios, é a divergência a devolver ao chat. (CLAUDE.md:162–180,193–221,233–238; anexo x_1_aval.txt:1)

**3. Obras anteriores a 11/12.** Estas têm registro de abertura anterior e saldo aberto na cópia, sem registro de ENTRADA localizado para a própria obra. O universo completo e a passagem por ENTRADA fora dos registros da cópia ficam **[nao verificado]**.

| Obras | Registro na cópia |
|---|---|
| O317, O10-D-PERMUTA-RECIPROCA | app/docs/BACKLOG.md:1808,2786 |
| NOTURNO-NAO-APURADO, INTERVALO-PRE-ASSINALADO-CONTRATO, DESLIGADO-PORTA-DO-CHAMADO | app/docs/BACKLOG.md:2128,2900,2350 |
| VAO-DA-JORNADA-JUIZ, PREVISTO-ZERADO-SEM-GUARDA, EC141-JORNADA-42H-1012-1110 | app/docs/BACKLOG.md:2396,1532,2010 |
| PIRAMIDE-DOS-JUIZES, CONSTRUTOR-FORA-DA-VPS-1012-0352, HOOK-STOP-9G-1012-1335 | app/docs/BACKLOG.md:2386,2955,2958; app/docs/RELATO.md:304,4119 |

MOTOR-LE-O-TURNO e TOLERANCIA-SEM-LEITOR têm ENTRADA registrada. FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO e COMPETENCIA-PAGA-UM-JUIZ têm despachos que citam ENTRADA no laço. A resposta completa à pergunta 2 nesses dois casos fica **[nao verificado]**. (app/docs/BACKLOG.md:2537,1845; app/docs/RELATO.md:2528–2530,2588–2593)

**4. Rito e selos.** A frase espera o pouso do wrapper. O corte 0950 antecipou a reescrita da própria CLÁUSULA PÉTREA, que já pousou. A ENTRADA original também já pousou. Para esta fatia nova, o wrapper da cópia ainda proíbe `CLAUDE.md` ao Codex. A fatia do wrapper segue depois da ESMERIL fatia 1. Depois da habilitação, vale mão única com opus final completo e `APROVA-DIFF` antes do merge. (app/docs/CORTES.md:687–689; app/docs/BACKLOG.md:2963; app/docs/RELATO.md:2401,9054; CLAUDE.md:297–305; bin/codex_pergunta.sh:283–290)

`test_claude_md_regras_preservadas.sh` lê o trecho pelo composto de regras e pelos hashes das linhas. `test_wrapper2_lista_fechada.sh` cobre a guarda do wrapper e o recibo, e `test_codex_pergunta.sh` tem o caso que recusa escrita em `CLAUDE.md`. Esses dois cobrem o rito de escrita. (bin/tests/test_claude_md_regras_preservadas.sh:66–75,116–128; bin/tests/test_wrapper2_lista_fechada.sh:21–45,122–143; bin/tests/test_codex_pergunta.sh:1003)

**5. Frase proposta.** Inserir no fim do item (c), imediatamente depois de ``PAREI so em lei ou `!`.`` e antes de `ENTRADA-DE-OBRA`. (CLAUDE.md:232–233)

> Antes de decidir o LACO e na proxima colheita de obra aberta antes de 11/12 sem registro de entrada, o Codex responde a pergunta 2 da ENTRADA-DE-OBRA pela funcao real, em colabs e minutos por competencia, e abaixo do limite reduz o escopo a lista ao DP ou aviso, respeitados os bloqueios e portoes vigentes.

A ressalva preserva os bloqueios já escritos. A frase e a linha no RELATO ficam para o pouso autorizado. (CLAUDE.md:162–172,301–305; anexo x_1_aval.txt:1) [nao verificado]

## 17/12 15:33 · sessao 276822ff8ca8 · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: cobrir a exclusão concorrente e unificar a leitura do catálogo e dos vínculos | onde: app/escala/views.py:149

## BLOQUEIO

**A c6 fecha o caso de criação da c5 e abre o caso inverso, de exclusão.** A lista e o fragmento agora carregam os vínculos antes da primeira avaliação do catálogo. Um tipo criado antes da leitura dos vínculos entra na árvore, no contador e no painel com `q` textual, horário ou vazio. O teste novo cobre as seis combinações de rota e busca. `app/escala/views.py:114` · `app/escala/views.py:133` · `app/escala/views.py:188` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:145`

**O `PROTECT` só segura o tipo enquanto existir uma referência no banco.** Depois que o Plano leu o vínculo, a edição de um vínculo pode trocar seu tipo, e a recusa de um aceite pode apagar o vínculo. Se era a última referência, a porta de exclusão pode apagar uma variante editável sem filhas antes da consulta ao catálogo. A requisição ainda tem a pessoa e o tipo antigo em memória. O caminho é demonstrável na árvore. Ocorrência em produção [nao verificado]. `app/escala/alimentacao.py:150` · `app/escala/models.py:1010` · `app/colaboradores/services/vinculo.py:276` · `app/chamados/services/acoes_chamado.py:143` · `app/colaboradores/services/vinculo.py:1035` · `app/escala/views.py:303` · `app/escala/services/cadastro_tipo.py:415`

- **Texto:** a pessoa que passou por praça e posto acessa um ID ausente em `textos` e lança `KeyError`. **Horário:** o ID ausente fica fora do recorte. **Sem `q`:** `painel=<id>` lança `KeyError` em `por_id`; sem painel, a pessoa fica no total da população e some da árvore e da soma dos contadores. O JSON monta os tipos a partir dos vínculos já carregados e escapa desse desencontro específico. `app/escala/views.py:129` · `app/escala/views.py:136` · `app/escala/views.py:143` · `app/escala/views.py:149` · `app/escala/views.py:157` · `app/escala/views.py:194` · `app/escala/views.py:226` · `app/escala/views.py:270`
- **Encerramento sem apagar:** preserva a referência. Se o fim retroativo passar a excluir o dia, a requisição em curso ainda conta o vínculo que já carregou. Fim no próprio dia é inclusivo nas duas leituras. **Consultas:** com `q`, a primeira iteração ocorre na busca; sem `q`, em `por_id`. A árvore e `uso` reutilizam o cache do mesmo `QuerySet`, com um `SELECT` de catálogo e um *prefetch* de blocos. A c6 acrescenta zero consultas em relação à c5. `app/colaboradores/services/vinculo.py:840` · `app/escala/alimentacao.py:213` · `app/escala/alimentacao.py:294` · `app/escala/views.py:142` · `app/escala/views.py:189` · `app/escala/views.py:218` · `x_6_delta_c6.txt:1`

## Conferência da obra

| Ponto | Veredito |
|---|---|
| **1. Escritores e leitores** | `_pessoas_por_tipo` produz os grupos em memória. A lista deriva `uso` com `len` e entrega os mesmos grupos ao painel. O fragmento usa a mesma view e o JSON conta as linhas que serializa do mesmo agrupador. O template lê `uso` e `grupos_painel`. A lixeira lê `editavel` e dois `Exists` sobre referências e filhas. A exclusão reconsulta e grava via `delete()`. Sobram dois `COUNT`s cadastrais na exclusão, por flag `ativa`, e uma consulta de vigência do quadro DP. São perguntas distintas da contagem diária. A memória de abertura grava no navegador. `app/escala/views.py:153` · `app/escala/views.py:189` · `app/escala/views.py:256` · `app/escala/views.py:270` · `app/escala/views.py:312` · `app/escala/services/cadastro_tipo.py:415` · `app/templates/escala/_tipos_resultado.html:23` · `app/templates/escala/_tipos_resultado.html:49` · `app/templates/escala/_tipos_resultado.html:76` · `app/templates/escala/tipos_lista.html:115` |
| **2. Universo** | Uma pessoa por vínculo decidido no dia. Afastado ou desligado entra se ainda tiver vínculo decidido. O desligamento fecha os ativos já começados, conserva o último dia e pode deixar um vínculo futuro cadastrado. Sem vínculo decidido, a pessoa fica fora. Entre dois vínculos vence a geradora válida da célula, mesmo se for de outro **tipo**. Geradora de outra **pessoa**, futura ou encerrada antes do dia deixa a pessoa fora mesmo com concorrente. Sem geradora, vence o maior par `(ativa, data_inicio)` entre os vigentes. A geradora inativa sem fim ainda pode responder pela célula na regra existente. `app/escala/views.py:114` · `app/escala/alimentacao.py:150` · `app/escala/alimentacao.py:213` · `app/escala/alimentacao.py:281` · `app/colaboradores/services/desligamento.py:185` · `app/colaboradores/services/vinculo.py:853` |
| **3. Filtro** | Praça **E** posto do vínculo decidido, depois `q`. Posto inválido ou inexistente zera as pessoas e fica com o valor recebido no chip. Posto vazio ou `todos` desliga esse corte. `q` só com espaços é descartado. Texto casa trecho contínuo em maiúsculas, preserva acento e trata aspas literalmente. A querystring é codificada. O `q` textual casa nome, CPF ou texto da escala. Um ou dois dígitos ASCII até 23 ativam só a faixa do início, conforme a regra do JS antigo. A busca antiga dobrava acentos e aceitava termos separados. `app/core/filtro.py:68` · `app/core/filtro.py:181` · `app/core/filtro.py:200` · `app/core/filtro.py:208` · `app/core/filtro.py:232` · `app/escala/views.py:95` · `app/escala/views.py:129` · `app/static/js/hasner-filter.js:4` |
| **4. Partial compartilhado** | O Plano, o drawer do Holerite e o Retrato da Folha incluem `_filtro_campos.html` via `_filtro_universal.html`. Só o Plano fornece as chaves novas. As outras duas telas seguem pelos ramos padrão de faixa, escala, rótulo e placeholder. Comparação de HTML renderizado [nao verificado]. `app/templates/core/_filtro_universal.html:22` · `app/templates/core/_filtro_campos.html:56` · `app/templates/core/_filtro_campos.html:91` · `app/templates/core/_filtro_campos.html:101` · `app/templates/escala/tipos_lista.html:69` · `app/escala/views.py:222` · `app/templates/holerite/_drawer_celula.html:49` · `app/holerite/views.py:457` · `app/templates/folha/retrato_folha.html:50` · `app/folha/views_retrato.py:298` |
| **5. JS e IDs retirados** | A busca na cópia não encontrou outro leitor executável das funções e IDs removidos no wizard, em static, em testes ou em outra casca. Os selos antigos leem `form-raiz-*` e `filho-row-*`, que continuam no HTML. A memória dos grupos mantém a chave antiga. A busca por horário continua no `q` global e perde a dica visível do campo antigo. Saíram a busca dentro do grupo e o clique genérico na linha. `x_1_diff.txt:1` · `x_2_brief.md:13` · `app/escala/tests/test_ui_editar_raiz.py:30` · `app/escala/tests/test_o74_pilula_le_desenho.py:27` · `app/templates/escala/_tipos_resultado.html:31` · `app/templates/escala/tipos_lista.html:89` · `app/escala/views.py:225` |
| **6. Gestos** | Com HTMX, o contador abre o painel preservando grupos abertos e fechados. Lápis e `+` no `summary` abrem o wizard e interrompem a propagação. A lixeira fica fora do `summary` e usa o diálogo da casa. Sem JS, `details` funciona nativamente, contador e lápis navegam pelo `href`, `+` fica inerte e a lixeira vai ao GET de exclusão. Na navegação completa do contador, o servidor pode abrir o grupo destacado pelo painel. A sonda anterior ao *settle* cancela a navegação real para medir o estado do grupo. Gestos com JS desligado em navegador [nao verificado]. `app/templates/escala/_tipos_resultado.html:7` · `app/templates/escala/_tipos_resultado.html:20` · `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:49` · `app/templates/escala/tipos_lista.html:108` · `app/escala/views.py:203` · `app/escala/tests/test_o122_etapa2_clique.py:87` |
| **7. Permissão e dados** | Para autenticado sem `ver_escalas`, lista e JSON comuns recusam com 302, e o fragmento recusa com 204 e aviso. O JSON ganha o **posto do vínculo**. O painel HTML entrega ID, nome, matrícula, empresa e posto. O CPF cadastrado serve à busca e fica fora dos campos serializados. Um CPF digitado em `q` pode voltar no input, no chip e nas URLs dos contadores. `app/escala/views.py:181` · `app/escala/views.py:268` · `app/colaboradores/mixins.py:334` · `app/core/respostas.py:159` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:468` · `app/templates/escala/_tipos_resultado.html:81` · `app/templates/core/_filtro_campos.html:106` · `app/templates/core/_filtro_ativos.html:14` |
| **8. Custo e ciclo** | Tetos de dados fora da casca: **7** lista ou fragmento, **8** lista DP, **5** JSON e até **1** a mais no JSON textual para blocos. Até o JSON de um tipo carrega todos os colaboradores. A memória cresce com colaboradores, células do dia, vínculos e postos, mais catálogo, blocos e textos conforme a leitura. Pico em bytes e SQL real da frota inteira [nao verificado]. Um ciclo em `template_pai` fica fora da recursão, que parte de pais nulos. O tipo pode sumir da árvore e ainda contribuir para `fu.n`. Ciclo na frota [nao verificado]. `app/escala/views.py:114` · `app/escala/views.py:136` · `app/escala/views.py:162` · `app/escala/views.py:226` · `app/escala/alimentacao.py:362` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:388` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:440` |

## 9. Selos e mutantes

- **c6:** m16 reintroduz a ordem da c5 e o anexo registra quatro erros e duas falhas. Pelo código, texto e painel sem `q` encontram os dois acessos por chave ausente, e horário perde a filha nova. m17 registra seis falhas de descarte. O teste exige linha, painel, pessoa, contador e total, além do JSON de controle. Tracebacks completos [nao verificado]. **Mutante que falta:** tirar a última referência de uma variante **depois** que o carregador a devolve e apagar o tipo **antes** do catálogo, cobrindo texto, horário e `q` vazio na lista e no fragmento. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:145` · `app/escala/views.py:149` · `app/escala/views.py:199` · `x_9_red.txt:67` · `x_9_red.txt:74`
- **REDs apresentados:** m01–m05 exercitam clique, estado aberto ou fechado, recarga, filtro e painel ausente sem clique. m06–m09 exercitam início, faixa, prioridade numérica e nome canônico. m10–m12 exercitam praça cumulativa e virada local nas duas portas. m13–m15 exercitam limites, texto inválido e consultas de blocos. Os asserts correspondem a esses comportamentos e o anexo registra as falhas. `app/escala/tests/test_o122_etapa2_clique.py:194` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:36` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:245` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:312` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:349` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:440` · `x_9_red.txt:2`
- **Demais testes novos:** vigência e geradora, paridade das três leituras, “Só em uso”, painel por pessoa, busca por nome e código, lixeira, orçamento geral, permissão e URL do contador têm asserts específicos. O anexo registra queda do clique combinado sob m05. O anexo não mostra um RED isolado pelo motivo pretendido para cada um dos demais [nao verificado]. `app/escala/tests/test_escala_roster.py:49` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:115` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:187` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:210` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:229` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:371` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:388` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:468` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:486` · `x_9_red.txt:10`

## 10. FILA

A leitura nova usa a juíza diária e lê a data local na borda. L1 falha na corrida descrita acima. L6 usa o aplicador da casa e a interpretação horária pedida na c3. L8 usa o diálogo da casa. Ações acima de um segundo para avaliar L5 [nao verificado]. `app/escala/alimentacao.py:362` · `app/escala/views.py:129` · `app/escala/views.py:185` · `app/escala/views.py:272` · `app/templates/core/_dialogo.html:223` · `x_2_brief.md:15`

1. **L2 e L4:** lixeira e porta calculam elegibilidade separadamente. Quem só lê ainda vê controles de escrita, e filha de sistema oferece lápis que recebe 400. `app/escala/views.py:189` · `app/escala/views.py:302` · `app/escala/views_wizard.py:63` · `app/templates/escala/_tipos_resultado.html:37`
2. **Sem JS:** `+` inerte e exclusão direta por GET, herdados da base. `x_1_diff.txt:1` · `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:50` · `app/escala/views.py:303`
3. **L7 e L10:** legenda embarcada e emojis de lua, cópia e lixeira. `app/docs/LEIS-UI.md:77` · `app/docs/LEIS-UI.md:120` · `app/templates/escala/_tipos_resultado.html:42` · `app/templates/escala/_tipos_resultado.html:48` · `app/templates/escala/_tipos_resultado.html:64`
4. **Relógio legado:** a ação de desvínculo ainda usa `datetime.date.today()`. `app/escala/views.py:416`
5. **Dois leitores do CSV:** cadastro e rótulo aceitam vírgula sobrando e até um campo de só vírgulas. `eh_dia_trabalho()` pode lançar `ValueError` nessas entradas. O teste novo cobre cadastro e busca, e o selo legado do DP já exercita a vírgula sobrando. `app/escala/models.py:410` · `app/escala/models.py:837` · `app/escala/models.py:966` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:312` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:247`
6. **Derivação paralela do rótulo:** em personalizada sem blocos legados, o rótulo pode exibir `horarios_por_dia` que a busca por `nome_canonico()` omite. O selo de busca exercita o caminho com bloco. `app/escala/models.py:449` · `app/escala/models.py:495` · `app/escala/views.py:95` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:295`

## 11. Portas de `TipoEscala`

- **Passam por `clean()`:** criação e edição pelo wizard, correção de folgas pelo chamado, admin, cópia, derivação automática e reclassificação, inclusive com `update_fields`. Todos chegam ao `save()` com `full_clean()`. O preview só monta um objeto em memória. `app/escala/views_wizard.py:98` · `app/escala/views_wizard.py:226` · `app/chamados/services/limbo_folgas.py:92` · `app/escala/admin.py:24` · `app/escala/services/cadastro_tipo.py:136` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/models.py:934`
- **Compatibilidade:** espaços e vírgula final com dias válidos passam. Campo vazio passa em ciclo não semanal. Campo preenchido e válido também passa quando copiado ou preservado de outro ciclo. CSV antigo inválido passa a barrar edição, cópia ou reclassificação, inclusive em ciclo não semanal. O wizard de edição reenvia o CSV em campo oculto. `app/escala/models.py:410` · `app/escala/models.py:837` · `app/escala/services/cadastro_tipo.py:264` · `app/escala/services/cadastro_tipo.py:406` · `app/templates/escala/wizard_tipo_escala.html:21` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:312`
- **Fora do `save()`:** `update`, `bulk_update`, `bulk_create` e carga bruta podem contornar a validação. A cópia tem teste que usa `bulk_create` para simular hierarquia legada. Nenhuma porta normal localizada grava o CSV por esses caminhos. Fixture ou semente inválida efetivamente carregada, cadastro legítimo atingido e presença de CSV inválido na frota [nao verificado]. Um CSV legado com índice como `7` pode lançar `IndexError` quando formatado, inclusive na busca textual do JSON novo. `app/escala/models.py:433` · `app/escala/models.py:471` · `app/escala/models.py:934` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:374` · `app/escala/views.py:136`

A sombra informa **5 pessoas e 5 tipos** com contagem alterada. Identidades, direção e causa [nao verificado]. O anexo registra **1.588 testes verdes** na candidata. Fiz a conferência só em leitura. Reexecução da suíte e confirmação independente do HEAD e da junção [nao verificado]. Uma janela de leitura excedeu o tamanho pedido. `x_4_medida.txt:3` · `x_9_red.txt:1` · `app/escala/models.py:399`

## 17/12 15:33 · sessao c3b44de5736f · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 17/12 15:32 · sessao ca8a59ed2b08 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

Implementei a c6. A pílula do titular usa `aguarda_o_colaborador` sobre as perguntas do próprio cartão. Se uma pergunta continua viva no destino cancelado, a pendência aparece no cartão que oferece o formulário. A fila do DP segue usando seus créditos. `app/chamados/services/fio.py:602` `app/chamados/services/verbos.py:30`

Os detalhes local e GLPI oferecem **Responder em Meu Atendimento** quando o titular tem uma pergunta pendente em um cartão visível. A pílula tem tooltip próprio. `app/chamados/views.py:212` `app/templates/chamados/detalhe_local.html:56` `app/templates/chamados/detalhe.html:49` `app/chamados/services/verbos.py:162`

O [r.md](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-152309/app/r.md:32) descreve nove mutantes independentes. Eles restauram os créditos na pílula, transferem a pergunta ao pai, contam pergunta sem vitalidade, retiram o link de cada detalhe, mostram o link ao gestor, ignoram a visibilidade, restauram o tooltip anterior ou introduzem consulta por cartão. Todos passaram em `git apply --check`.

O RED ORM, a suíte e a falha esperada com cada mutante ficam para o Code. O Python disponível não tem `django.core` e o brief veda acesso ao banco. [nao verificado] [nao verificado]

## 17/12 15:32 · sessao f48ea69aa757 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: cobrir --encadeia válido e corrigir a resolução de anexo | onde: bin/codex_runner_compara.py:74

**BLOQUEIO — 2**

1. **A matriz pode ficar verde com o cabeçalho encadeado divergente.** Os dois casos com `--encadeia` terminam em rc 2, antes do executor. Trocar `msg_` por `mensagem_` só na linha `COMMIT:` do wrapper passaria por toda a matriz, embora mudasse o stdin de um construtor com cadeia válida. A linha atual bateu na sonda em memória. Falta um caso que chegue ao executor e mate essa mutação. `bin/codex_runner_compara.py:74`, `bin/codex_runner_compara.py:579`, `bin/codex_pergunta.sh:896`, `bin/codex_runner.py:321`
2. **Um anexo com quebra de linha no fim do nome pode produzir bytes diferentes.** Para dois arquivos vizinhos, `nota` e `nota\n`, com conteúdos distintos, a chamada com `nota\n` passa pelo teste `-f` do wrapper. A substituição `$(realpath …)` remove a quebra final e o `cat` lê `nota`. O runner preserva a quebra no caminho resolvido e lê `nota\n`. Os rótulos do anexo coincidem. Confirmei a remoção da quebra pelo Bash em memória. A matriz só usa `anexo-a` e `anexo-b`. `bin/codex_pergunta.sh:164`, `bin/codex_pergunta.sh:880`, `bin/codex_runner.py:242`, `bin/codex_runner.py:294`, `bin/codex_runner_compara.py:131`

**Brief e paridade do stdin**

| Item | Veredito |
|---|---|
| 1. Montagem e ordem | As molduras conferem na sonda em memória com os cinco papéis, construtor com e sem cadeia, com e sem dado e pergunta sem quebra final. A matriz chega ao stdin em `construtor`, `leitura` e `sonda`, sempre com a mesma pergunta terminada em LF. `prompt_ordem` combina sonda e dois anexos. A resolução de caminho tem a divergência acima. `bin/codex_runner.py:313`, `bin/codex_pergunta.sh:887`, `bin/codex_runner_compara.py:86`, `bin/codex_runner_compara.py:131`, `bin/codex_runner_compara.py:275` |
| 2. Raspagem e recusas | Usa o raspador existente com `python3 -I` e destino `SESSAO.md`. Falha do envelope ou do raspador retorna rc 4 antes do executor. Há REDs que exigem uma chamada e rc 97 quando a recusa é removida. `bin/codex_runner.py:281`, `bin/codex_runner.py:297`, `bin/codex_runner.py:479`, `bin/codex_pergunta.sh:878`, `bin/codex_runner_compara.py:770`, `bin/codex_runner_compara.py:1164` |
| 3. Corte | Ambos cortam o raspado em 300.000 bytes, sem aviso. Conferi em memória os três insumos do selo. No de 300.001 bytes, `0xc3` fica no prompt, `0xa9` fica fora e o rodapé começa no byte seguinte. `bin/codex_runner.py:308`, `bin/codex_runner.py:337`, `bin/codex_pergunta.sh:884`, `bin/codex_pergunta.sh:911`, `bin/codex_runner_compara.py:124` |
| 4. Comparação | O replay registra os bytes em hexadecimal. O comparador ajusta só o caminho da worktree no cabeçalho do construtor. Em divergência, informa tamanho, SHA-256 e primeira posição. `bin/codex_runner_compara.py:348`, `bin/codex_runner_compara.py:492`, `bin/codex_runner_compara.py:579` |
| 5. Envelope | A fixture instala o falso, inclusive com saída em stderr e falha injetável. O wrapper recebe esse caminho pelo ambiente e o runner usa o executável da fixture. `bin/codex_runner_compara.py:242`, `bin/codex_runner_compara.py:269`, `bin/codex_pergunta.sh:877`, `bin/codex_runner.py:281` |
| 6. Evidência da rodada | O código imprime HEAD, os três SHA-256 e a fixture. Confere `abriu` e `fechou` para a mesma vaga, obra e PID. A inicialização em `main` casa com a ref gravada pela fixture. A pendência da r3 fechou no código. O vínculo do placar à r5 ainda está em fila. `bin/codex_runner_compara.py:216`, `bin/codex_runner_compara.py:234`, `bin/codex_runner_compara.py:512`, `bin/codex_runner_compara.py:652`, `x_6_entrega_r5.md:9` |

**Prova de mudança no texto.** No caso `leitura_rc_75`, alterei em memória só a linha do wrapper de `Toda afirmacao` para `toda afirmacao`. O comparador devolveu `executor.stdin`, com 446 bytes dos dois lados, SHA-256 distintos e primeira diferença na posição 122, `t` no wrapper e `T` no runner. Usei um hash de fixture simulado de 40 caracteres e a pergunta do caso. Esse é um caso que falharia. A linha `COMMIT:` tem o furo de cobertura do bloqueio 1. `bin/codex_pergunta.sh:901`, `bin/codex_runner.py:327`, `bin/codex_runner_compara.py:100`, `bin/codex_runner_compara.py:492`

**Isolamento.** Na matriz e no RED, o wrapper encontra o falso no `PATH` da fixture e o runner recebe seu caminho conferido. `CODEX_VIVO`, `LOGD` e `TMPDIR` apontam para a fixture. Os REDs de isolamento usam destinos sentinela dentro da pasta descartável. Nessa via, a vaga é da fixture e o executor recebe o raspado ou nenhuma chamada nas duas recusas. Os mutantes que passam o bruto o entregam ao replay falso. A pergunta segue literal nos dois lados. A variação de `vagas.log` do anexo fica sem atribuição à rodada **[nao verificado]**. `bin/codex_runner_compara.py:242`, `bin/codex_runner_compara.py:308`, `bin/codex_runner_compara.py:362`, `bin/codex_runner_compara.py:967`, `bin/codex_pergunta.sh:672`, `bin/codex_pergunta.sh:909`, `bin/codex_runner.py:294`, `bin/codex_runner.py:479`, `x_4_matriz_e_red.txt:21`

**FILA — 2**

1. **Vincular o placar à r5.** A seleção tem 54 casos, sete deles `NAO COBERTO`, e sete mutantes novos da guarda 3. A entrega traz comandos e patches. O extrato traz os totais, mas faltam as linhas `HEAD`, `SHA256` e `VAGA` da execução integral. A cópia disponível também não resolveu `HEAD`. A igualdade de todos os casos, a preservação dos resultados anteriores e o RED integral no hash pedido ficam **[nao verificado]**. `bin/codex_runner_compara.py:104`, `bin/codex_runner_compara.py:131`, `bin/codex_runner_compara.py:759`, `x_3_entrega.md:11`, `x_4_matriz_e_red.txt:18`, `x_6_entrega_r5.md:9`
2. **Completar as sondas de stdin.** Levar `censo`, `verificador` e a pergunta sem LF até o replay. Guardar no RED a troca de uma linha comum do wrapper demonstrada acima. `bin/codex_runner_compara.py:65`, `bin/codex_runner_compara.py:131`, `bin/codex_runner_compara.py:275`, `bin/codex_runner_compara.py:579`

A primeira coleta pediu janelas maiores que o limite e teve saída truncada. As sondas foram em memória, sem rodar a matriz ou o RED integrais. `bin/codex_runner.py:1`, `bin/codex_runner_compara.py:1`

**Próxima fatia proposta, só em cópia, após fechar a guarda 3**

- **Guardas.** Portar o pré-check de saída e de topologia do construtor. Começar pelos casos `leitura_com_flag_em_final` e `common_dir_sem_sitio`. A troca do wrapper segue condicionada ao aval do Ronald. `bin/codex_runner_compara.py:104`, `bin/codex_pergunta.sh:232`, `bin/codex_pergunta.sh:553`, `app/docs/BACKLOG.md:3367`
- **CENSO FECHADO.** A fixture fornece repositório normal ou bare, worktree, resposta e `LOGD`. Wrapper e runner leem os caminhos resolvidos e o `git-common-dir`. O comparador lê rc, motivo, chamadas, artefatos e trilha de vaga. `bin/codex_runner_compara.py:208`, `bin/codex_runner_compara.py:254`, `bin/codex_pergunta.sh:130`, `bin/codex_runner_compara.py:422`, `bin/codex_runner_compara.py:512`
- **RED.** Retirar a reserva de `final/` ou a exigência de sítio da vaga deve derrubar a recusa esperada. Na cura, ambos recusam com zero chamadas e zero abertura de vaga. `bin/codex_runner_compara.py:104`, `bin/codex_runner_compara.py:428`, `bin/codex_pergunta.sh:553`, `bin/codex_pergunta.sh:749`

## 17/12 15:29 · sessao e4b10d719513 · BO-PILULA-DISSONANTE-FALLBACK · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: cobrir pela rota a falha da partição e corrigir a origem da contagem da Central | onde: app/chamados/services/painel.py:230

**Bloqueios**

1. **A Central quebra se `particionar_verbos` falhar também na montagem do painel.** A rota chama `montar_contexto_painel` antes do `render`. A exceção da partição sobe sem tratamento e a mensagem de indisponibilidade fica inacessível. O teste renderiza os templates com o contexto injetado, pulando justamente a chamada que quebra. [app/chamados/views.py:728](/home/ronald/codex_ws/042b0f56ea3a0b49bf78d0a13952daf04377253b/app/chamados/views.py:728) · [app/chamados/services/painel.py:230](/home/ronald/codex_ws/042b0f56ea3a0b49bf78d0a13952daf04377253b/app/chamados/services/painel.py:230) · [app/chamados/tests/test_badge_topo_coerente.py:70](/home/ronald/codex_ws/042b0f56ea3a0b49bf78d0a13952daf04377253b/app/chamados/tests/test_badge_topo_coerente.py:70)
2. **Um gestor sem `is_staff` e com colaborador pode ver a própria fila sob o rótulo “pra decidir (validar + decidir)”.** A rota admite gestores por grupo. Para esse usuário, o contexto fornece `qs_na_fila(f_colab=...).count()` e o painel o imprime como soma administrativa. O cruzamento de universos já existia no diff anterior. Para um gestor sem `is_staff` e sem colaborador, faltam as duas chaves e o painel fica com os rótulos sem números. Staff sem colaborador recebe o contexto de staff. `app/chamados/views.py:37`, `app/core/context_processors.py:154`, `app/core/context_processors.py:159`, `app/core/context_processors.py:185`, `app/templates/chamados/painel_gestao.html:200`, `x_1_diff.patch` [nao verificado em produção]

**Conferido**

- No ramo staff, sem lavra e com falha no cálculo, o badge resolve para `None` e registra `WARNING` com a exceção. Os dois templates usam `== None` com o `SimpleLazyObject`. No render de teste, a falha mostra “Contagem indisponível” no título do topo, sem bolinha, e no painel, com `17 registrados`. Zero dá título “Chamados”, sem bolinha, e `0 pra decidir` no painel. Com Validar 2 e Decidir 3, ambos mostram 5. `app/core/context_processors.py:87`, `app/core/context_processors.py:154`, `app/templates/base.html:173`, `app/templates/chamados/painel_gestao.html:200`, `app/chamados/tests/test_badge_topo_coerente.py:61`
- Os leitores de produção do **contexto** são `base.html` e `painel_gestao.html`. A auditoria lê o **campo lavrado**. O diff preserva o cálculo individual, a lavra e `badge_registrados`. A asserção anterior de coerência foi preservada e o tripwire ainda encontra `qs_na_fila` nos ramos de registrados e colaborador. `app/templates/base.html:173`, `app/templates/chamados/painel_gestao.html:200`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1298`, `app/core/context_processors.py:131`, `app/core/context_processors.py:185`, `app/chamados/tests/test_badge_topo_coerente.py:29`, `app/core/tests/test_tripwire_contagem_de_pendencia.py:392`
- O recorte fornecido como `x_9_red.txt` relata 66 testes aprovados na candidata e falha nos cinco mutantes. As asserções cobram o retorno à fila, a troca de `None` por zero, a remoção do log, zero marcado como indisponível no topo e a manchete incorreta no painel. Os patches exatos dos mutantes e a execução em produção ficam [nao verificado]. `x_9_red.txt:1`, `x_9_red.txt:2`, `x_9_red.txt:5`, `x_9_red.txt:8`, `x_9_red.txt:10`, `x_9_red.txt:12`, `app/chamados/tests/test_badge_topo_coerente.py:49`

**Fila**

1. Com cálculo vivo positivo e sem lavra, o título termina em “atualizado” sem idade. O teste confere apenas o trecho anterior. `app/core/context_processors.py:124`, `app/templates/base.html:175`, `app/chamados/tests/test_badge_topo_coerente.py:85`
2. `app/msg_construtor_c1.txt`, pedido no brief, está ausente na cópia. `x_2_brief.md:32`

## 17/12 15:25 · sessao 9af36d6d68f7 · PAUTA-09-TERCEIRO-LADO · construtor · origem=Code

A B7 agora pede o devido em memória para a 09 guardada. O comando conta e identifica quem ficou sem apuração, segue para a próxima pessoa e propaga falhas técnicas antes da escrita. [Comando](/home/ronald/wt-codex-pauta-09-terceiro-lado-152011/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125)

O teste via `call_command` cobra `123 → 0`, `com_diferenca=1`, a Pauta para o DP e a igualdade de todos os campos de `FechamentoMensal` e `DiaPago` após dry e escrita. [Teste da 09](/home/ronald/wt-codex-pauta-09-terceiro-lado-152011/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:103) [nao verificado]

Os quatro mutantes passaram individualmente em `git apply --check`. Eles omitem `calcular_devido`, contam a ausência como `sem_movimento`, suprimem a identificação e o motivo, ou omitem `propagar_falha`. A execução do RED, dos mutantes e da suíte fica com o Code [nao verificado]. [r.md](/home/ronald/wt-codex-pauta-09-terceiro-lado-152011/app/r.md:15) [nao verificado]

## 17/12 15:22 · sessao 552e0088908b · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar C1–C6 com commit real e conferir os mutantes | onde: app/chamados/tests/test_o317_b1_lavra_unica.py:141

Diff pronto na cópia. O lote compartilha a chave `(empresa, colaborador, mês, ano)` entre a REGEN e os eventos pós-commit. A REGEN registra a chave quando o escritor confirma a lavra. Os eventos ainda podem lavrar as demais chaves, inclusive a competência vizinha. Cada ato tem seu próprio conjunto e o rollback descarta os callbacks que o capturaram. [passivo_validado.py](/home/ronald/wt-codex-o317-144755/app/chamados/services/passivo_validado.py:442) · [regen_exportada.py](/home/ronald/wt-codex-o317-144755/app/ponto/portas/regen_exportada.py:269) · [fechamento.py](/home/ronald/wt-codex-o317-144755/app/ponto/services/fechamento.py:2150) [nao verificado]

Escrevi C1–C6 antes da cura. A tentativa de RED na base parou no import de `django.core`, antes de abrir o banco. Os testes contam `UPDATE` de cifras e gravações de `DiaPago motor`. C6 mede as escritas das duas conexões. Sintaxe, espaços e `git apply --check` dos seis blocos abaixo passaram. RED funcional, suíte e morte dos mutantes [nao verificado]. [manage.py](/home/ronald/wt-codex-o317-144755/app/manage.py:11) · [contagem das lavras](/home/ronald/wt-codex-o317-144755/app/chamados/tests/test_o317_b1_lavra_unica.py:98) · [C6](/home/ronald/wt-codex-o317-144755/app/chamados/tests/test_o317_b1_lavra_unica.py:252) [nao verificado]

LEI-AKITA padrao=Single Writer Principle · [GLOSSÁRIO](/home/ronald/wt-codex-o317-144755/app/docs/GLOSSARIO.md:12)

**Mutantes independentes, aplicáveis sobre a cura a partir da raiz do repositório**

**(a) Retira a supressão.** C1 e C6 devem acusar a repetição após a REGEN, e C2 deve acusar a repetição entre batidas do grupo livre [nao verificado]. [C1 e C2](/home/ronald/wt-codex-o317-144755/app/chamados/tests/test_o317_b1_lavra_unica.py:141) · [C6](/home/ronald/wt-codex-o317-144755/app/chamados/tests/test_o317_b1_lavra_unica.py:252)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2214,8 +2214,6 @@
                         continue
                     if lavras_do_ato is not None:
                         chave_do_ato = (atual.empresa_id, colaborador_id, _m, _a)
-                        if chave_do_ato in lavras_do_ato:
-                            continue
                     opcoes = {'pautas_dp': pautas_do_evento} if serializar or pautas_dp is not None else {}
                     processados = recalcular_fechamento_mes(
                         _m, _a, colaborador_ids=[colaborador_id], motivo_exportada=motivo, **opcoes)
```

**(b) Retira mês e ano da chave.** C5 deve acusar a falta da lavra vizinha [nao verificado]. [C5](/home/ronald/wt-codex-o317-144755/app/chamados/tests/test_o317_b1_lavra_unica.py:234)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2213,7 +2213,7 @@
                     if chave in competencias:
                         continue
                     if lavras_do_ato is not None:
-                        chave_do_ato = (atual.empresa_id, colaborador_id, _m, _a)
+                        chave_do_ato = (atual.empresa_id, colaborador_id)
                         if chave_do_ato in lavras_do_ato:
                             continue
                     opcoes = {'pautas_dp': pautas_do_evento} if serializar or pautas_dp is not None else {}
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -313,7 +313,7 @@
                                     'sem_cobertura': [_x.isoformat() for _x in _sem_cobertura],
                                     'ambiguos': [_x.isoformat() for _x in _ambiguos]})
     if lavras_do_ato is not None and lavrados:
-        lavras_do_ato.add((colaborador.empresa_id, colaborador.pk, mes, ano))
+        lavras_do_ato.add((colaborador.empresa_id, colaborador.pk))
     logger.warning('REGEN-EM-EXPORTADA colab=%s competencia=%02d/%s celulas=%s hash %s -> %s campos=%s '
                    'autor=%s motivo=%s', colaborador.pk, mes, ano, _n, _h_antes, _h_depois, _mudaram,
                    getattr(autor, 'username', '?'), motivo[:120])
```

**(c) Guarda a supressão na conexão e só a limpa no commit.** C4 deve acusar a falta de lavra no novo ato livre após o rollback [nao verificado]. [C4 rollback](/home/ronald/wt-codex-o317-144755/app/chamados/tests/test_o317_b1_lavra_unica.py:192) [nao verificado]

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2151,12 +2151,16 @@
     """Os eventos do lote capturam as lavras da REGEN e dos callbacks do mesmo ato."""
     # Cada atomic do lote tem seu conjunto. Um rollback descarta os callbacks
     # que o capturaram, e o próximo ato cria seu próprio conjunto.
-    lavradas = set()
+    from django.db import transaction
+
+    conexao = transaction.get_connection()
+    lavradas = conexao.__dict__.setdefault('_lavras_pendentes_o317', set())
     marca = _LAVRAS_DO_ATO.set((colaborador_id, lavradas))
     try:
         yield lavradas
     finally:
         _LAVRAS_DO_ATO.reset(marca)
+        transaction.on_commit(lavradas.clear)
 
 
 def recalcular_por_evento(colaborador, quando, *, motivo, dias_da_jornada=None,
```

**(d) Usa o predicado de `mudou` para decidir a supressão.** C1 com hashes iguais deve acusar a segunda lavra [nao verificado]. [C1 com hash igual](/home/ronald/wt-codex-o317-144755/app/chamados/tests/test_o317_b1_lavra_unica.py:292)

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -312,7 +312,7 @@
                                     'vinculos': [[_e.pk, _a.isoformat(), _z.isoformat()] for _e, _a, _z in _plano],
                                     'sem_cobertura': [_x.isoformat() for _x in _sem_cobertura],
                                     'ambiguos': [_x.isoformat() for _x in _ambiguos]})
-    if lavras_do_ato is not None and lavrados:
+    if lavras_do_ato is not None and _h_antes != _h_depois:
         lavras_do_ato.add((colaborador.empresa_id, colaborador.pk, mes, ano))
     logger.warning('REGEN-EM-EXPORTADA colab=%s competencia=%02d/%s celulas=%s hash %s -> %s campos=%s '
                    'autor=%s motivo=%s', colaborador.pk, mes, ano, _n, _h_antes, _h_depois, _mudaram,
```

**(e) Suprime só por ter passado pela REGEN.** C1 com retorno de zero lavras da REGEN deve acusar a falta da lavra pelo evento [nao verificado]. [C1 sem lavra da REGEN](/home/ronald/wt-codex-o317-144755/app/chamados/tests/test_o317_b1_lavra_unica.py:300)

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -312,7 +312,7 @@
                                     'vinculos': [[_e.pk, _a.isoformat(), _z.isoformat()] for _e, _a, _z in _plano],
                                     'sem_cobertura': [_x.isoformat() for _x in _sem_cobertura],
                                     'ambiguos': [_x.isoformat() for _x in _ambiguos]})
-    if lavras_do_ato is not None and lavrados:
+    if lavras_do_ato is not None:
         lavras_do_ato.add((colaborador.empresa_id, colaborador.pk, mes, ano))
     logger.warning('REGEN-EM-EXPORTADA colab=%s competencia=%02d/%s celulas=%s hash %s -> %s campos=%s '
                    'autor=%s motivo=%s', colaborador.pk, mes, ano, _n, _h_antes, _h_depois, _mudaram,
```

**(f) Converte recusa da REGEN em retorno normal.** C4 deve acusar o plantio que escapou do rollback do par [nao verificado]. [C4 recusa](/home/ronald/wt-codex-o317-144755/app/chamados/tests/test_o317_b1_lavra_unica.py:215)

```diff
diff --git a/app/chamados/services/passivo_validado.py b/app/chamados/services/passivo_validado.py
--- a/app/chamados/services/passivo_validado.py
+++ b/app/chamados/services/passivo_validado.py
@@ -536,8 +536,8 @@
         local['regen'] = regenerar_em_exportada(colab, dias[0], dias[-1], mes, ano,
                                                 autor=user, motivo=MOTIVO, hoje=hoje, pauta_dp_propria=True,
                                                 lavras_do_ato=lavras)
-    except RegenRecusada as e:
-        raise RegenRecusadaDoPar(str(e)) from e
+    except RegenRecusada:
+        return
     if local['regen'].get('mudou'):
         local['pauta'] = _pauta_da_competencia(colab, mes, ano, local['regen'], user, causa=causa)
     else:
```

C3 cobre as cercas existentes. Os mutantes descritos para esses controles são fazer `competencia_fechada` aceitar o mensal aprovado e fazer `empresas_com_competencia_guardada` devolver um conjunto vazio. As falhas esperadas são, respectivamente, plantio indevido e alteração do gravado protegido [nao verificado]. [C3](/home/ronald/wt-codex-o317-144755/app/chamados/tests/test_o317_b1_lavra_unica.py:169) · [F6](/home/ronald/wt-codex-o317-144755/app/ponto/janelas.py:87) · [GUARDA](/home/ronald/wt-codex-o317-144755/app/ponto/services/fechamento.py:1868)

## 17/12 15:22 · sessao f3ce9e1ad1ea · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: alinhar crédito, rótulo e ação no cartão e nos detalhes do titular | onde: app/chamados/services/fio.py:648

## BLOQUEIO

1. **C2.1 fechou para uma pergunta isolada. O cartão ainda pode atribuir a pendência ao lado errado.** Com duas perguntas vivas no mesmo chamado, uma respondida e outra em branco, o crédito contém os dois sinais. O juiz dá precedência a `admin_validar`, então o cartão aberto diz **Com o DP** enquanto a pergunta em branco oferece **Enviar resposta**. O teste de lote cria uma pergunta por chamado e só mede os dois momentos dessa pergunta. A contradição original reaparece no caso misto. `app/chamados/services/raiox.py:155` `app/chamados/catalogo/natureza.py:50` `app/chamados/services/verbos.py:162` `app/templates/chamados/partials/_card_atendimento.html:79` `app/templates/chamados/partials/_card_atendimento.html:166` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:160`
   
   O caminho inverso também existe. Com pai aberto e destino cancelado, o crédito vai ao pai, mas a pergunta continua ancorada no destino para renderização. O pai pode dizer **Falta a sua resposta** sem oferecer aquela pergunta. A fila e o cartão usam o mesmo juiz com universos diferentes. Se o destino estiver vivo e silenciado, o lote do cartão o exclui e pode creditar o pai. O lote do detalhe e o universo vivo da fila ainda incluem o destino. Sem destino, crédito e botão recaem no pai. Com destino vivo presente nos dois recortes, recaem no destino. A pergunta conversacional passa pelo mesmo crédito, e a fixture nova usa pai e destino com o mesmo ID. É uma divergência de alimentação e de âncora sob a L2. `app/chamados/tests/test_creditos_perguntas_invariantes.py:37` `app/chamados/tests/test_creditos_perguntas_invariantes.py:45` `app/chamados/services/fio.py:119` `app/chamados/services/fio.py:345` `app/chamados/services/fio.py:648` `app/chamados/services/janela_colab.py:69` `app/chamados/services/raiox.py:169` `app/chamados/services/painel.py:155` `app/chamados/views.py:219` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:166` `app/docs/LEIS-UI.md:23`

2. **Os dois detalhes dizem ao titular que falta a resposta, mas só oferecem comentário livre.** No detalhe local, as perguntas estão no bloco `is_gestor`. O formulário do titular grava follow-up. No detalhe GLPI, o formulário também grava follow-up, desta vez no GLPI. A resposta da pergunta tem porta própria em Meu Atendimento. O selo dos detalhes cobra a pílula para os dois perfis e passa mesmo sem uma ação que quite a pendência. A mensagem nova pode levar o titular a enviar um comentário e continuar devendo a resposta. `app/chamados/views.py:272` `app/chamados/views.py:565` `app/templates/chamados/detalhe_local.html:274` `app/templates/chamados/detalhe_local.html:371` `app/chamados/services/acoes_chamado.py:292` `app/templates/chamados/detalhe.html:119` `app/chamados/views.py:309` `app/chamados/views.py:1244` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:219`

**C2.2 fechou no código.** Histórico, painel da justificativa e pauta tardia exibem **Encerrado · Resolvido / Fechado / Cancelado / Superado**, com o desfecho no corpo. O histórico diz **Encerrado em** quando há carimbo. O escritor preenche esse campo nas transições terminais e o limpa ao voltar à vida. O título longo de `superado` fica inteiro no tooltip, e a primeira palavra vai no texto visível. `app/chamados/services/verbos.py:100` `app/chamados/services/verbos.py:177` `app/chamados/models.py:247` `app/chamados/models.py:258` `app/templates/relatorios/historico_chamados.html:122` `app/templates/relatorios/historico_chamados.html:130` `app/templates/ponto/partials/painel_justificativa.html:79` `app/chamados/services/resposta_tardia.py:64` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:87`

## FILA

1. **API e app nativo.** `/api/chamados/v2/` entrega o código em `status` e mantém um mapa próprio em `status_display`. O mapa produz **Aberto**, **Resolvido** e **Fechado**, tem chave `em_atendimento` e cai para o código cru em `em_analise`, `registrado`, `cancelado` e `superado`. A mensageria também transmite o código em `status_local` e `situacao`. O texto que o APK ou o copiloto efetivamente mostra a partir desses campos fica [nao verificado]. `app/api/urls.py:73` `app/api/views.py:955` `app/api/views.py:1113` `app/api/views_mensageria.py:430` `app/api/views_mensageria.py:1101`
2. **PDF do histórico.** A pessoa com `ver_relatorios` vê o código cru impresso na linha do PDF. O HTML já usa o rótulo de registro. Os dois aplicadores do filtro continuam em funções distintas, dívida anterior em relação à L6. `app/relatorios/views.py:933` `app/relatorios/views.py:800` `app/relatorios/views.py:973` `app/relatorios/pdf_chamados.py:116` `app/templates/relatorios/historico_chamados.html:122` `app/docs/LEIS-UI.md:68`
3. **URL fora das quatro opções.** Com colaborador encontrado, `status=cancelado`, `superado` ou `registrado` filtra aquele estado. Um valor arbitrário consulta a igualdade literal e retorna vazio se não houver linha correspondente. Como o seletor não tem a opção pedida, o navegador apresenta **Todos** e o próximo envio do formulário, inclusive pelo botão PDF, pode limpar o recorte. No painel de gestão, o parâmetro homônimo ainda admite `historico` como recorte de exibição. `app/relatorios/views.py:768` `app/relatorios/views.py:800` `app/templates/relatorios/historico_chamados.html:55` `app/templates/relatorios/historico_chamados.html:80` `app/templates/chamados/painel_gestao.html:429` `app/chamados/services/painel.py:303`
4. **Texto anterior ainda visível.** Os detalhes continuam dizendo **Resolvido em** para qualquer chamado com o carimbo terminal, e **Este chamado está fechado** no ramo `fechado`. O manual ainda ensina os nomes antigos do seletor. O aviso de SLA grava **chamado aberto há** no fio. São leitores ou frases anteriores ao recorte. A tabela GLPI tem um mapa próprio para o estado remoto. O JS da fila usa o estado local em `data-status` para comparar filtros, e a célula visível recebe o rótulo do verbo. Nos caminhos de push conferidos, o texto usa o assunto ou a mensagem do DP. Outros consumidores de e-mail, push ou JS que exibam o estado local ficam [nao verificado]. `app/templates/chamados/detalhe.html:58` `app/templates/chamados/detalhe.html:150` `app/templates/chamados/detalhe_local.html:65` `app/templates/chamados/detalhe_local.html:408` `app/templates/core/manual.html:207` `app/chamados/management/commands/alertar_chamados_sla.py:44` `app/chamados/glpi_client.py:126` `app/templates/chamados/partials/tabela_chamados.html:43` `app/templates/chamados/painel_gestao.html:392` `app/templates/chamados/partials/_lista_chamados.html:80` `app/chamados/services/acoes_chamado.py:309`
5. **O modal tem uma saída além do GET de gestão.** O GET exige gestor. O POST HTMX recusado por falta de permissão pode devolver o mesmo fragmento com contexto administrativo e com o rótulo sem a pendência do titular. Esse ramo já existia. Uso efetivo em produção [nao verificado]. `app/chamados/views.py:885` `app/chamados/views.py:1417` `app/chamados/views.py:1428` `app/chamados/services/fio.py:731` `app/templates/chamados/partials/modal_fio.html:103`

## Escrita, leitura e público

| Campo ou fonte | Quem escreve e quem lê |
|---|---|
| `status_local` | `abrir` e `criar` gravam no nascimento. `transicionar` chega ao escritor `_gravar_estado`. A atribuição de `models.py:383` é uma simulação em memória revertida no `finally`. Motor, fila, histórico e API leem o código persistido. `app/chamados/models.py:141` `app/chamados/models.py:214` `app/chamados/models.py:242` `app/chamados/models.py:313` `app/chamados/models.py:383` `app/chamados/models.py:398` `app/chamados/models.py:1038` `app/chamados/models.py:1162` `app/chamados/services/painel.py:155` `app/relatorios/views.py:800` `app/api/views.py:1113` |
| `ESPERA_COLAB` e `ESTADO_TITLE` | São declarados em `verbos.py`. O primeiro dá a mensagem ao titular. O segundo descreve o estado no tooltip e também serve à fila, ao seletor de transição e ao desfecho do registro. O rótulo visível do titular incorpora responsabilidade além do estado persistido. `app/chamados/services/verbos.py:100` `app/chamados/services/verbos.py:114` `app/chamados/services/verbos.py:139` `app/chamados/services/verbos.py:149` `app/chamados/services/verbos.py:167` `app/chamados/services/verbos.py:177` |
| `status` do histórico | O `<select>` envia o código por GET. A view aplica igualdade a `status_local`, em conjunto com os demais filtros. Os quatro valores consultam os mesmos conjuntos do diff. No HTML, opção e linha vêm de `rotulo_de_registro` e correspondem nos quatro casos. `app/templates/relatorios/historico_chamados.html:15` `app/templates/relatorios/historico_chamados.html:55` `app/templates/relatorios/historico_chamados.html:122` `app/chamados/templatetags/chamados_tags.py:82` `app/chamados/templatetags/chamados_tags.py:89` `app/chamados/catalogo/motor.py:29` `app/relatorios/views.py:797` |

- **Titular.** Meu Atendimento resolve o colaborador pelo usuário logado e inclui o cartão em Pendências e Solicitações. O partial carrega a biblioteca no próprio arquivo. Nos estados terminais, cartão e detalhes dizem **Encerrado** e põem o desfecho no tooltip. Para `aberto`, o tooltip ainda diz **aguardando primeira análise**, inclusive quando o texto diz **Falta a sua resposta**. `app/chamados/views.py:576` `app/templates/chamados/meu_atendimento.html:127` `app/templates/chamados/meu_atendimento.html:144` `app/templates/chamados/partials/_card_atendimento.html:4` `app/templates/chamados/partials/_card_atendimento.html:18` `app/chamados/services/verbos.py:100` `app/chamados/services/verbos.py:167`
- **Gestor.** Os dois detalhes atendem também à gestão. A view força a indicação de pendência pessoal a `False` para gestor, inclusive ao abrir o chamado do titular. Assim o gestor nunca recebe **Falta a sua resposta** nesses GETs. O fio do colaborador e o painel de turno têm entrada de gestão, e o modal tem a ressalva da fila acima. `app/chamados/views.py:212` `app/chamados/views.py:235` `app/chamados/views.py:374` `app/chamados/views.py:358` `app/chamados/views.py:675` `app/chamados/views.py:885`
- **Registro.** Histórico exige `ver_relatorios`, justificativa exige `ver_justificativas` e a pauta vai ao DP. Os dois detalhes e o histórico carregam `chamados_tags` nos próprios templates, e o painel da justificativa também carrega a biblioteca localmente. Os blocos `with` fecham no próprio arquivo. O botão PDF continua no partial da L9. A L7 está atendida nos rótulos alterados, e a divergência da L2 está nos bloqueios. `app/relatorios/views.py:750` `app/ponto/views.py:1741` `app/chamados/services/resposta_tardia.py:66` `app/templates/chamados/detalhe.html:4` `app/templates/chamados/detalhe.html:48` `app/templates/chamados/detalhe_local.html:4` `app/templates/chamados/detalhe_local.html:55` `app/templates/relatorios/historico_chamados.html:2` `app/templates/relatorios/historico_chamados.html:80` `app/templates/relatorios/historico_chamados.html:124` `app/templates/ponto/partials/painel_justificativa.html:1` `app/templates/ponto/partials/painel_justificativa.html:81` `app/docs/LEIS-UI.md:77` `app/docs/LEIS-UI.md:95`

## Pauta, selos e classes

A pauta tardia passa por `escrever`, que grava texto, âncora e destinatário. O Copiloto recebe `p.texto` da aba e o imprime como texto. A busca e a contagem da aba usam destinatário e estado da pauta. Os dedupes e regex encontrados usam marcadores de outras famílias. O selo antigo procura a âncora e `RESPOSTA-TARDIA`, preservados nesta volta. Leitor que dependa de `ja fechado`, `ja resolvido`, `ja cancelado` ou `ja superado` [nao verificado]. `app/pautas/services.py:176` `app/pautas/services.py:203` `app/pautas/services.py:327` `app/pautas/views.py:40` `app/templates/core/_copiloto.html:406` `app/pautas/semanal.py:199` `app/chamados/services/fabrica_da_celula.py:326` `app/chamados/tests/test_resposta_tardia.py:66`

| Mutantes do anexo, na ordem | Asserção que deve acusar pela leitura |
|---|---|
| M01–M04 | M01 cartão, M02 justificativa, M03 linha do histórico e M04 opções manuais. Os testes renderizam os templates e conferem texto, `title` ou opção selecionada. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:38` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:44` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:72` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:79` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:113` |
| M05–M07 | M05 apaga o desfecho da fonte comum, e as expectativas independentes de data/desfecho, opções e pauta mordem. M06 volta à palavra crua na pauta. M07 perde um `value`. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:87` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:101` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:120` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:140` |
| M08–M12 | M08 perde o sinal do titular no cartão, M09 perde o desfecho da linha, M10 volta a dizer `Resolvido:`, M11 ignora a fonte mesmo imprimindo as mesmas palavras e M12 escreve a tupla de estados à mão. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:50` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:87` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:129` `app/chamados/tests/test_contract_status_literal.py:50` |
| M13–M15 | M13 passa a consultar por cartão. M14 e M15 fazem, respectivamente, o detalhe local e o GLPI perderem o sinal do titular. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:177` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:201` |

O anexo registra **98 testes verdes** na candidata e **15 mutantes vermelhos** na c4, declarada com o mesmo código de produto. As contagens são compatíveis com as asserções acima. A identidade do hash não pôde ser conferida por Git na cópia, que veio sem `.git`. A execução por mutante na c5 e a asserção exata de cada falha ficam [nao verificado]. [nao verificado]

O falso do cartão injeta separadamente `viva`, `resposta_enviada` e `bola_com_a_pessoa`. O teste de lote usa ORM, mas monta pai e destino iguais e grava a resposta legada por `update`, sem passar pelo POST. O teste da pauta para na chamada de `escrever`. Os detalhes simulam o GLPI indisponível e conferem só o cabeçalho. Faltaram mutantes que **troquem pai por destino em um lote único**, **mantenham uma pergunta pendente ao responder outra** e **preservem a pílula enquanto retiram a ação do detalhe**. Faltou também um caso HTTP que cobre o resultado dos quatro filtros e de um valor fora do seletor. Entre os selos antigos localizados, `Fechado` pertence ao `title` do seletor de movimento, e o teste anterior da pauta cobra o marcador. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:50` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:101` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:135` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:160` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:196` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:201` `app/chamados/tests/test_bo_rotulo_encerrado.py:95` `app/chamados/tests/test_resposta_tardia.py:68`

A implementação usa o juiz de dono existente e mantém as portas de escrita no modelo e na pauta. A reprovação é pela derivação em recortes e âncoras diferentes e por selos que não alcançam esses casos. `status_local` continua com o sentido de estado persistido. O duplo uso de `status` como estado ou recorte de exibição aparece no painel de gestão e fica na fila. Ocorrência e volume dos casos em produção [nao verificado]. `app/chamados/services/verbos.py:162` `app/chamados/services/fio.py:345` `app/chamados/services/fio.py:648` `app/chamados/models.py:214` `app/chamados/services/resposta_tardia.py:66` `app/chamados/services/painel.py:303`

## 17/12 15:19 · sessao e0b05cd53d23 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: rodar a matriz e o RED completos | onde: bin/codex_runner_compara.py:216

A fixture agora inicializa o Git com `--initial-branch=main`, a mesma branch em que grava o commit de teste. Retirar essa opção em uma sonda com `master` como branch padrão reproduziu `HEAD_DA_COPIA_INDETERMINADO`: o HEAD apontava para `master`, que estava sem commit. O diff está na cópia. [Inicialização da fixture](/home/ronald/wt-codex-esmeril-da-fabrica-151352/bin/codex_runner_compara.py:216) · [Leitura do HEAD](/home/ronald/wt-codex-esmeril-da-fabrica-151352/bin/codex_runner_compara.py:652) [nao verificado]

- `comparador_na_viva`: o controle retornou `ARVORE_VIVA`. Ao remover a primeira conferência da política, o mutante chegou a `FIXTURE_INICIADA`. [bin/codex_runner_compara.py:1045](/home/ronald/wt-codex-esmeril-da-fabrica-151352/bin/codex_runner_compara.py:1045)
- `pasta_fora_do_git`: ao remover a conferência da pasta, o mutante chegou a `FIXTURE_INICIADA` nas duas variantes, com e sem `--caso`. [bin/codex_runner_compara.py:1067](/home/ronald/wt-codex-esmeril-da-fabrica-151352/bin/codex_runner_compara.py:1067)
- `tipo_de_artefato`: passou pela entrada interna `--runner`, que retorna antes da leitura do HEAD. O controle deu `DIVERGENTE`; o mutante que trata o diretório como ausente deu `IGUAL`. [Chamada interna](/home/ronald/wt-codex-esmeril-da-fabrica-151352/bin/codex_runner_compara.py:569) · [Mutante](/home/ronald/wt-codex-esmeril-da-fabrica-151352/bin/codex_runner_compara.py:1070) [nao verificado]

As sondas focadas usaram Git bare descartável e adaptaram a criação da worktree e a chamada interna. Matriz e RED completos [nao verificado]. A partir de `app/`, use uma pasta descartável vazia em `PASTA_DESCARTAVEL_VAZIA`. [Argumentos do comparador](/home/ronald/wt-codex-esmeril-da-fabrica-151352/bin/codex_runner_compara.py:632)

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -B ../bin/codex_runner_compara.py \
  --pasta "$PASTA_DESCARTAVEL_VAZIA" --wrapper ../bin/codex_pergunta.sh \
  --runner ../bin/codex_runner.py

PYTHONDONTWRITEBYTECODE=1 python3 -B ../bin/codex_runner_compara.py \
  --pasta "$PASTA_DESCARTAVEL_VAZIA" --wrapper ../bin/codex_pergunta.sh \
  --runner ../bin/codex_runner.py --red
```

## 17/12 15:17 · sessao 41d8b86f9dae · PAUTA-09-TERCEIRO-LADO · censo · origem=Code

RESUMO: achado | proximo: RED da 09 pela porta real do comando | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126

## 1. ENTRADA-DE-OBRA

**Já faz?** O comando consulta a entrega e lê o mensal gravado, mas, na 09 guardada, a chamada que deveria calcular o devido recebe esse mesmo mensal. O laudo relata `123/123`, `sem_movimento` e nenhuma Pauta de diferença na fixture. A cópia confirma o caminho causal. A execução da fixture nesta cópia e a emissão desse resultado ao DP estão [nao verificado]. `x_laudo_b7.md:1` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114–132` · `app/ponto/services/fechamento.py:766–783`

**Quanto afeta?** O dado raspado registra **3 colaboradores, col570, col820 e col876, com +18,03 h de HE no ensaio antigo pela função real**, com o gravado intacto. Esse total é do ensaio da variante. O número de colaboradores e dias atingidos pelo B7 na cópia, os dois deltas por rubrica, as ausências de resposta e a diferença perante o TXT vigente ou o efetivamente pago no Domínio estão [nao verificado]. Os 64 citados na saída da guarda pertencem ao corte histórico da 09. `x_aval_pauta09.txt:1` · `x_pauta_09.md:5,13` · `app/ponto/services/fechamento.py:37–44` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:54–57`

**Cabe na origem?** Sim. B7 é fatia da **PAUTA-09-TERCEIRO-LADO**, confirmada pelo item 3. O comando já é a origem da comparação e o fechamento já oferece a leitura do devido. A valoração por jornada pertence ao motor. O aval fornecido resolve a divergência de destino ainda aberta na cópia e pede o RED pela porta real antes da cura, em mão única. `x_aval.txt:1` · `x_backlog.txt:1` · `app/docs/RELATO.md:3` · `app/docs/BACKLOG.md:3346` · `app/ponto/services/fechamento.py:627–651` · `CLAUDE.md:159–165`

**Sonda de leitura pronta para a sombra.** Rodar o bloco no `tenant_command shell` do schema da sombra. Ele mede **gravado → apurado pela regra da 09**, imprime as rubricas divergentes por `colNN` e conta as saídas, incluindo mensal fora do universo e pessoa elegível sem mensal. Usa o universo, o K6, a comparação e o recálculo reais. O rumo **apurado → simulado por jornada** depende da entrada em memória descrita na seção 5. Na mesma foto, colher os dias pelo `resultado.dia_da_jornada` do motor e comparar HE50/100, parcelas noturnas, DSR e saldo mensal de banco. Execução e resultados da sombra [nao verificado]. `app/ponto/services/fechamento.py:505,627–651,434–439` · `app/folha/export.py:668–706` · `app/ponto/portas/regen_exportada.py:77–84,342–346` · `app/ponto/motor_calculo_v2.py:3011` · `app/ponto/management/commands/aplicar_09_corte_b.py:71–78`

```python
from collections import Counter

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from folha.export import competencia_entregue
from ponto.models import FechamentoMensal
from ponto.portas.regen_exportada import _diferente, valores_do_gravado
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

mes, ano = 9, 2026
with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    agora = timezone.now()
    elegiveis = set(universo_da_competencia(mes, ano).values_list("pk", flat=True))
    com_mensal = set(FechamentoMensal.objects.filter(
        mes=mes, ano=ano,
    ).values_list("colaborador_id", flat=True))
    entrega, contagem = {}, Counter()

    for colab in Colaborador.objects.filter(pk__in=elegiveis | com_mensal).order_by("pk"):
        empresa = colab.empresa_id
        if empresa not in entrega:
            entrega[empresa] = competencia_entregue(empresa, mes, ano)
        pago = valores_do_gravado(colab, mes, ano) if entrega[empresa] else None
        if not entrega[empresa] or pago is None or colab.pk not in elegiveis:
            motivo = ("nao_entregue" if not entrega[empresa] else
                      "sem_gravado" if pago is None else "fora_do_universo")
            contagem[motivo] += 1
            print(f"col{colab.pk}", motivo)
            continue

        devido = recalcular_fechamento_mes(
            mes, ano, colaborador_ids=[colab.pk], somente_leitura=True,
            calcular_devido=True, propagar_falha=True, agora=agora,
        ).get(colab.pk)
        if devido is None:
            contagem["sem_devido"] += 1
            print(f"col{colab.pk}", "sem_devido")
            continue

        dif = {k: (v, devido[k]) for k, v in pago.items()
               if k not in ("mes", "ano") and _diferente(v, devido[k])}
        contagem["com_diferenca" if dif else "sem_movimento"] += 1
        if dif:
            print(f"col{colab.pk}", dif)

    print(dict(contagem), "universo", len(elegiveis | com_mensal))
```

## 2. Caminho inteiro do comando

1. `handle` valida a competência e a lista fechada de PKs, deduplica os IDs e mede a lista inteira antes da escrita. `_medir` resolve os colaboradores, tira o hash e chama uma vez por empresa `competencia_entregue`, o K6. O K6 exige `ExportacaoDominio` vigente e sem invalidação para a empresa e a competência. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:65–119` · `app/folha/export.py:668–706`
2. **Pago** vem de `valores_do_gravado`, que busca `FechamentoMensal` por colaborador, mês e ano e recorta o `CAMPOS` canônico. O cabeçalho descreve o gravado conferido **neste ato** e orienta conferir o pago no Domínio. `app/ponto/portas/regen_exportada.py:62–84` · `app/ponto/management/commands/aplicar_09_corte_b.py:71–78` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:54–57,121–125`
3. **Devido atual do comando** vem de `recalcular_fechamento_mes(..., somente_leitura=True).get(pk)`. `calcular_devido` fica no padrão `False`. A guarda da 09 intersecta o universo com as empresas entregues pelo mesmo K6, lê o próprio mensal, destaca a instância e devolve o mesmo `CAMPOS`. O comando compara os campos com `_diferente` e classifica como `sem_movimento`, fora do laço que gera a Pauta. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126–132,160–167` · `app/ponto/services/fechamento.py:627–632,718–720,766–783,1841–1846,1867–1879,2088–2101` · `app/ponto/portas/regen_exportada.py:342–346`
4. **Com `calcular_devido=True`**, o caminho passa pela janela da empresa, pelas batidas e células, pelas fatias de vínculo e por `get_motor_cct(colab, fatia_ini, ...)`. Na cópia, a fábrica escolhe classe e régua pelo cadastro e pela CCT. Para `Motor12x36ComEscala`, a HE normal vem do ramo histórico **por par** de `Motor12x36.calcular_periodo`. O Cartório responde **versão 1** para a 09, mas esse seletor versiona a regra do Cartório. A fábrica desta cópia carece do seletor de versão de HE descrito no laudo da candidata. `app/ponto/services/fechamento.py:828–843,935–968,413–418` · `app/core/regua_cct.py:428–479` · `app/ponto/motor_calculo_v2.py:3141–3167,3839–3846,3928–3960` · `app/ponto/services/cartorio.py:161–166,284–303` · `x_laudo_b7.md:1,3`
5. O fechamento devolve a apuração em memória. Para diferenças, o comando monta cabeça e filhas. Em `--escrever`, reserva antes o JSON de reversão, trava pessoa e mensal, reconfere o hash e deduplica pela chave de colaborador e competência. `--reverter` cancela pela porta da Pauta e pula as já feitas pelo DP. `app/ponto/services/fechamento.py:1139–1156,1356–1362` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:143–227,230–242,249–294`

## 3. O devido da 09 e o terceiro lado

- **Regra vigente da 09.** A L-092 e a emenda da L-113 preservam o gravado da exportada guardada e mandam levar ao DP os dois números. O devido é a apuração dos fatos da competência, com a janela da empresa, cadastro, batidas, pausas e decisões aplicáveis. A L-097 mantém pendente a HE fora da janela sem autorização. Na saída, preserva o trecho trabalhado e o noturno conforme a emenda, enquanto classifica a HE desse trecho. A L-110 exige gabarito pela regra escrita. O resultado histórico do motor serve como referência para medir a divergência. `app/docs/LEIS.md:117,127,138,160–161` · `app/ponto/services/fechamento.py:832–843,935–968`
- **Terceiro lado.** Continua fazendo sentido como comparação em memória sobre os mesmos pares, dias e decisões. A L-085 fixa o dia da jornada, o corte de HE manda descontar o previsto uma vez por jornada e o V3-HE-ANCORA define o transbordo da última ponta em ordem reversa. A declaração da regra nova previa horizonte oficial desde a 11 e simulação da 09. O encerramento da PAR deixou a HE por jornada à espera de medida e o aval do item 3 confirmou a dona do B7. Assim, a Pauta distingue **gravado → apuração histórica da 09 → simulação com HE por jornada**. A candidata encerrada carece de efeito oficial. `app/docs/LEIS.md:119` · `app/docs/PROMPTS.md:1744,3837,3840–3841,3913,3966` · `x_pauta_09.md:5` · `x_aval.txt:1` · `x_backlog.txt:1`

## 4. CENSO FECHADO

Fronteira do B7, da leitura de entrega e cifras até a escrita da Pauta, com as portas vizinhas que usam as mesmas autoridades. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98–139,143–227` · `app/ponto/services/fechamento.py:627–657`

- `app/folha/export.py:668` (lê a entrega vigente, usada pelo comando e pela guarda).
- `app/ponto/services/fechamento.py:1802` (lê empresas exportadas pelos marcos e pelo K6).
- `app/ponto/portas/regen_exportada.py:62` (lê a impressão do mensal).
- `app/ponto/portas/regen_exportada.py:77` (lê as cifras gravadas pelo recorte canônico).
- `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98` (lê a lista, a entrega, o pago e o devido).
- `app/ponto/services/fechamento.py:766` (leitor padrão da guardada, devolve o mensal).
- `app/ponto/services/fechamento.py:935` (monta o motor por fatia).
- `app/core/regua_cct.py:428` (fábrica de escala e régua CCT).
- `app/ponto/services/cartorio.py:284` (lê a versão da regra do Cartório pelo horizonte).
- `app/ponto/motor_calculo_v2.py:2742` (lê pares julgados e registra o dia da jornada).
- `app/ponto/motor_calculo_v2.py:3146` (apura a HE histórica por par).
- `app/ponto/motor_calculo_v2.py:2922` (lê as HEs dos pares para o DSR semanal).
- `app/ponto/services/fechamento.py:1356` (devolve as cifras em memória).
- `app/escala/folgas.py:838` (outro consumidor explícito de `calcular_devido`, com Pauta própria em `app/escala/folgas.py:858`).
- `app/ponto/services/fechamento.py:2104` (leitura padrão do mensal usada por espelho e cartão).
- `app/folha/views.py:182` (lê o fechamento padrão para classificar e montar o TXT).
- `app/folha/management/commands/simular_folha.py:130` (lê o fechamento padrão na simulação da folha).
- `app/ponto/services/diff_frota.py:84` (lê o recálculo em memória para DIFF).
- `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:230` (lê a Pauta existente para deduplicar).
- `app/pautas/services.py:113` (formata as cifras na Pauta).
- `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:157` (escreve a reversão, com atualização em `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:207`).
- `app/pautas/services.py:203` (escreve cabeça e filhas pela porta de Pauta).
- `app/pautas/services.py:317` (escreve cancelamento pela mesma autoridade de Pauta).
- `app/pautas/views.py:33` (lê a caixa de Pautas pelo serviço).
- `app/ponto/services/fechamento.py:1363` (escreve cifras do mensal, com `update` para o outro ramo em `app/ponto/services/fechamento.py:1386`).
- `app/ponto/services/dia_pago.py:394` (escreve a lavra de `DiaPago`, chamada quando `grava` em `app/ponto/services/fechamento.py:1417`).
- `app/ponto/services/fechamento.py:1522` (emite aviso automático de exportada no ramo escritor).
- `app/ponto/portas/regen_exportada.py:274` (porta vizinha que chama o recálculo escritor e retrata `DiaPago`).
- `app/ponto/services/fechamento.py:1645` (restaura mensal conhecido, com veto pela linha da guarda em `app/ponto/services/fechamento.py:1675`).
- `app/ponto/services/fechamento.py:1590` (escreve aprovação em lote, com aprovação individual em `app/ponto/services/fechamento.py:1602`).

## 5. Menor desenho, RED, controles e mutantes

**Desenho.** No comando, pedir `somente_leitura=True, calcular_devido=True` para a apuração histórica. Para a terceira cifra, transportar uma opção de chamada restrita à Pauta da 09 e à leitura pura. Na origem, aplicar a valoração por jornada após fixar os pares e antes do DSR, só na classe exata `Motor12x36ComEscala` com ciclo `12x36`. Reusar a base líquida da HE, o limite já julgado, a decisão da janela, o tratamento do suprimido e a autoridade do split noturno. A opção cabe como argumento transitório. O comando recebe e apresenta as cifras, com motivo quando faltarem insumos da simulação. O registro do Cartório continua respondendo pelo horizonte oficial. A menor entrega que já cabe na cópia é a comparação histórica de dois lados. O terceiro requer alteração no motor, sujeita ao `!` específico dessa zona. `app/ponto/services/fechamento.py:627–651,935–968` · `app/ponto/motor_calculo_v2.py:1127–1147,1975–1992,2018–2040,2742–2745,2859,3053–3094,3141–3167,3959–3960` · `app/ponto/services/cartorio.py:162–166` · `app/docs/LEIS.md:59–62` · `CLAUDE.md:118–119` · `x_aval_pauta09.txt:1` · `x_pauta_09.md:5,9–11`

**Respostas esperadas, antes do código.** Usar `call_command` com entrega vigente real, mensal semeado e batidas da fixture, no padrão do teste do próprio comando. Execução dos REDs e mutantes [nao verificado]. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:55–94` · `app/docs/LEIS.md:138` · `x_aval.txt:1`

| Caso pela porta real | Resposta esperada |
|---|---|
| **R1. 09 guardada, mensal com `horas_reflexo_dsr=123`, nenhuma HE apurável.** | `123 → 0` no reflexo, `com_diferenca=1`, cabeça e filha em `--escrever`. No defeito atual, o laudo observa o autoespelho. `app/ponto/motor_calculo_v2.py:2922–2946` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:103–122` · `x_laudo_b7.md:1` |
| **R2. 09 guardada, duas bases elegíveis de 360 e 450 min na mesma jornada, limite líquido de 660 min, sem suprimido, com gravado igual à apuração histórica.** | **HE50/HE100 em minutos `0/0 → 0/0 → 120/30`**. A diferença exclusiva do terceiro lado gera Pauta. Com uma semana completa, um dia trabalhado, DSR devido e nenhuma outra HE, o reflexo é `0 → 0 → 15 h`. Gabarito sintético. `app/docs/LEIS.md:119` · `app/docs/PROMPTS.md:3837` · `app/ponto/motor_calculo_v2.py:3146–3167,2922–2946` |
| **R3. Mesmas pontas da fixture, com o excedente fora da janela e sem autorização, e um segundo colaborador apurável.** | O trecho pendente acrescenta **0 min de HE** à simulação. Se faltarem insumos para produzir o terceiro lado, a saída registra o motivo e o segundo colaborador segue. `app/docs/LEIS.md:117` · `app/ponto/motor_calculo_v2.py:1950–1973,3053–3058` · `x_pauta_09.md:5,11` |

**Controles.** Um só par, dois dias de jornada distintos, virada de meia-noite, outra classe ou ciclo, folga/feriado, empresa sem TXT vigente, sem mensal e fora do universo. Preservar os contratos de dry, reversão e deduplicação, inclusive Pauta já feita. Conferir antes/depois todos os campos de `FechamentoMensal` e `DiaPago`, além do TXT vigente. O hash atual do comando tem exclusões. `app/docs/LEIS.md:117,119` · `app/ponto/motor_calculo_v2.py:2742–2778,3121–3139,3948–3960` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:134–202,223–248,387` · `app/ponto/portas/regen_exportada.py:56–74` · `x_pauta_09.md:5`

**Mutantes a matar.** Omitir `calcular_devido` com R1. Descontar o previsto por par, deixar a Pauta depender só de `pago ≠ histórico` ou aplicar a HE depois do DSR com R2. Contar a cauda pendente ou perder a linha de ausência com R3. Afrouxar o recorte por classe/ciclo, ligar a lavra em leitura ou perder a deduplicação com os controles. `app/ponto/services/fechamento.py:720,766,1417` · `app/ponto/motor_calculo_v2.py:2859,2929–2946,3151–3167` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130–132,160,183–196`

## 6. Arquivos previstos × obras em voo

Para os dois lados, o menor diff é **comando e teste do comando**. A simulação acrescenta a passagem explícita em `app/ponto/services/fechamento.py` e a valoração em `app/ponto/motor_calculo_v2.py`, condicionada ao aval de motor. O registro pedido para a sequência é `logs/PAUTA-09-TERCEIRO-LADO/PROXIMO.md`. Diff das outras árvores e identidade Git da cópia no hash informado [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:103` · `app/ponto/services/fechamento.py:935` · `app/ponto/motor_calculo_v2.py:2859` · `CLAUDE.md:119` · `x_aval.txt:1`

| Obra | Cruzamento na cópia |
|---|---|
| **RECALCULO-APAGA-APROVACAO** | Arquivo comum `fechamento.py`. B8 é o escritor concorrente, na leitura do mensal, `save()` e aprovação. B7 usa o caminho de leitura. B8 tem prioridade registrada. `app/docs/BACKLOG.md:3344` · `app/ponto/services/fechamento.py:1139–1173,1356–1370,1602–1607` |
| **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO** | Contrato comum de fechamento lido e proteção da 09. A cadeia c95 segue e a aplicação do passivo espera B1. B7 opta pelo devido no próprio comando, deixando os leitores normais sob o contrato padrão. `app/docs/BACKLOG.md:2618` · `app/docs/PROMPTS.md:3967` · `app/ponto/services/fechamento.py:2104–2112` · `app/folha/views.py:181–188` |
| **O317 B1** | A REGEN e o evento da batida alcançam o recálculo escritor. A lavra duplicada pertence à O317. O B7 usa somente a porta de leitura. `app/docs/BACKLOG.md:3345` · `app/chamados/services/passivo_validado.py:534` · `app/ponto/portas/regen_exportada.py:264–283` · `app/ponto/registro_batida.py:254–261` |
| **PORTA-DO-EXPORT-SEM-BECO** | B7 consome o K6. B3 trata a ordem de aprovação e validação do layout do POST, depois da fatia que retém só o colaborador com HE pendente. `app/folha/export.py:668` · `app/folha/views.py:187–221,237–248` · `app/docs/BACKLOG.md:2513` · `x_aval.txt:1` |

## 7. Perguntas de lei

**Zero para o recorte B7.** A lei e os cortes escritos respondem a proteção da 09, a janela e a decisão de HE, o dia da jornada, o desconto único e o destino da terceira cifra. A pendência é de **medida** e de **aval explícito para tocar o motor nesta fatia**. O aval de destino manda abrir o registro e fazer o RED. O corte anterior sobre a Pauta veda a volta de motor por aquela pergunta. `app/docs/LEIS.md:117,119,127,138,160–161` · `app/docs/PROMPTS.md:1744,3837,3840–3841` · `CLAUDE.md:119` · `x_aval_pauta09.txt:1` · `x_aval.txt:1`

## 17/12 15:17 · sessao f318f20ec341 · LASTRO-PARTE-2-FILA-OPUS · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e conferir os REDs e os mutantes | onde: app/ponto/services/dia_do_colab.py:156

A frase passou a dizer “A ata registra 1 batida(s) guardada(s) como sobra.” A contagem vem de `sobras_da_ata(cel.ata)`. Padrão literal **Single Source of Truth / Aggregate Root**. `app/ponto/services/dia_do_colab.py:156`, `app/escala/services/leitor_celula.py:247`, `app/docs/GLOSSARIO.md:11`

| Defeito | Arquivo e linha da cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| A luz `19:10` acende o marco `19:30` e também consta em `orfas`. A frase publica uma sobra lavrada. | `app/ponto/services/dia_do_colab.py:158` | Duas marcas batidas, uma sobra e ausência da afirmação de que a batida ficou sem marco. `app/api/tests/test_dia_do_colab.py:257` | API do dia e ficha do colaborador. `app/api/views_mensageria.py:1993`, `app/colaboradores/services/ficha.py:282` |
| A ata legada com `n_orfas=1` perdia a contagem. Ata sem campos de sobra e ata com `orfas=[]` pedem silêncio. | `app/ponto/services/dia_do_colab.py:156` | Cobra uma sobra na ata legada e silêncio nos dois casos vazios. `app/api/tests/test_dia_do_colab.py:275` | A grade usa o mesmo leitor. `app/escala/services/leitor_celula.py:546` |

Os dois testes novos rodaram em memória com a função da cópia e os leitores reais. Na base, o primeiro falhou porque a frase dizia que a batida não casou com marco nenhum, e o segundo falhou porque a frase calava com `n_orfas=1`. Na cura, os dois passaram, incluindo os subcasos de silêncio. A suíte Django e os testes da API ficam [nao verificado]. `app/api/tests/test_dia_do_colab.py:272`, `app/api/tests/test_dia_do_colab.py:287`

### Mutantes

Os quatro patches independentes passaram em `git apply --check` sobre a cura. `app/ponto/services/dia_do_colab.py:156`

**M1 — Voltar a ler `orfas` direto.** Cai no caso legado, que perde a contagem. `app/api/tests/test_dia_do_colab.py:287`

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -154,5 +154,5 @@
     if apagados:
         partes.append('Faltou: %s.' % ', '.join(m['marco'] for m in apagados))
-    n_sobras = len(sobras_da_ata(cel.ata))
+    n_sobras = len((cel.ata or {}).get('orfas') or ())
     if n_sobras:
         partes.append('A ata registra %d batida(s) guardada(s) como sobra.' % n_sobras)
```

**M2 — Voltar ao texto antigo.** Caem os casos da luz `19:10` e da ata legada, ambos pela redação. `app/api/tests/test_dia_do_colab.py:272`, `app/api/tests/test_dia_do_colab.py:287`

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -156,5 +156,5 @@
     n_sobras = len(sobras_da_ata(cel.ata))
     if n_sobras:
-        partes.append('A ata registra %d batida(s) guardada(s) como sobra.' % n_sobras)
+        partes.append('Ha %d batida(s) no dia que nao casaram com marco nenhum.' % n_sobras)
     vivas = [p for p in perguntas if p['ainda_viva']]
     if vivas:
```

**M3 — Calar sempre.** Caem os dois casos que exigem a publicação de uma sobra. `app/api/tests/test_dia_do_colab.py:272`, `app/api/tests/test_dia_do_colab.py:287`

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -154,7 +154,4 @@
     if apagados:
         partes.append('Faltou: %s.' % ', '.join(m['marco'] for m in apagados))
-    n_sobras = len(sobras_da_ata(cel.ata))
-    if n_sobras:
-        partes.append('A ata registra %d batida(s) guardada(s) como sobra.' % n_sobras)
     vivas = [p for p in perguntas if p['ainda_viva']]
     if vivas:
```

**M4 — Contar só quando nenhum marco acendeu.** Cai no caso da luz `19:10`, que perde a sobra. `app/api/tests/test_dia_do_colab.py:272`

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -155,5 +155,5 @@
         partes.append('Faltou: %s.' % ', '.join(m['marco'] for m in apagados))
     n_sobras = len(sobras_da_ata(cel.ata))
-    if n_sobras:
+    if n_sobras and not any(m['acendeu_por'] for m in marcos):
         partes.append('A ata registra %d batida(s) guardada(s) como sobra.' % n_sobras)
     vivas = [p for p in perguntas if p['ainda_viva']]
```

## 17/12 15:15 · sessao ad82924cd1f6 · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

Implementei `he_sem_decisao` no fim da cadeia do juiz. Com o cadastro ligado, o dia acima do limite retém só o colaborador. Uma decisão vigente de sim ou não devolve a elegibilidade. A medição conserva os dias no carimbo e atualiza o retrato antes de concluir. [Juiz do TXT](/home/ronald/wt-codex-porta-do-export-sem-beco-145537/app/folha/export.py:1109) · [Medição](/home/ronald/wt-codex-porta-do-export-sem-beco-145537/app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29)

O POST gera o TXT para os elegíveis. Quando todos ficam retidos e há HE pendente, a resposta mostra os dias e os links da Gestão de HE, sem download nem registro de exportação. No ranking, o título aparece no tooltip e os links ficam disponíveis no contexto da view. [Geração](/home/ronald/wt-codex-porta-do-export-sem-beco-145537/app/folha/views.py:231) · [Ranking](/home/ronald/wt-codex-porta-do-export-sem-beco-145537/app/relatorios/views.py:1724)

O [r.md](/home/ronald/wt-codex-porta-do-export-sem-beco-145537/app/r.md:1) contém o diff completo e nove mutantes aplicáveis. Eles apagam, respectivamente, a publicação do motivo, o uso do predicado, a leitura da decisão viva, a atualização do retrato, a exclusão da HE da soma empresarial, a condição do cadastro, os casos na mensagem da porta, a resposta de todos retidos e o tipo próprio no Retrato. [Blocos dos mutantes](/home/ronald/wt-codex-porta-do-export-sem-beco-145537/app/r.md:22)

**Testes vizinhos ajustados** [nao verificado]

- `test_MORDE_falhas_da_empresa_excluem_a_he_mesmo_com_o_cadastro_ligado` e `test_MORDE_recusa_estrutural_conserva_suporte_e_a_he_fica_na_mensagem_individual`, pela L-097 item 2 emendada. [B1](/home/ronald/wt-codex-porta-do-export-sem-beco-145537/app/folha/tests/test_b1_portao_he_nasce_desligado.py:21)
- `test_os_tipos_do_aval_e_a_hora_extra_sem_decisao`, pelo novo tipo do Retrato. [Vocabulário do Retrato](/home/ronald/wt-codex-porta-do-export-sem-beco-145537/app/folha/tests/test_retrato_folha_quadros.py:192)

Atualizei a descrição em `configuracao_efeito.py` e mantive o `help_text` do modelo para evitar uma migração de metadados. [Inventário](/home/ronald/wt-codex-porta-do-export-sem-beco-145537/app/core/configuracao_efeito.py:234) · [Campo](/home/ronald/wt-codex-porta-do-export-sem-beco-145537/app/colaboradores/models.py:113)

Validei a sintaxe, a aplicação dos nove patches e trechos do juiz em memória. A matriz Django, os REDs em execução, a suíte e o resultado na competência 11 ficam **[nao verificado]**. [Verificação](/home/ronald/wt-codex-porta-do-export-sem-beco-145537/app/r.md:17) [nao verificado]

## 17/12 15:14 · sessao dac0fc9fb1d9 · PAR-ENCERRA-ITEM3-1712-1510 · verificador · origem=Code

RESUMO: verde | proximo: fechar o registro da resposta e seguir a fila | onde: app/docs/RELATO.md:5

**1. Regras vivas.** O aval é compatível com as regras conferidas. A1 fica registrado sem abrir obra nem construtor, conforme a ENTRADA-DE-OBRA. B3 espera o pouso da fatia que usa a mesma porta. B3 e B7 exigem RED pela porta real antes da cura. B7 mantém intacto o gravado da 09, conforme a L-092. `x_aval.txt:1` · `CLAUDE.md:233–238` · `.claude/skills/fila-e-dossie/SKILL.md:32–35` · `.claude/skills/cura-e-selos/SKILL.md:16` · `app/docs/CORTES.md:689` · `app/docs/CORTES.md:691` · `app/docs/LEIS.md:127`

**2. Defeitos e donas.**

- **A1 · O69.** Quando nenhuma das duas fatias sobrepostas tem dia atribuído pela célula, ambas usam a faixa inteira, podem admitir as mesmas batidas e concatenam os períodos apurados. A O69 trata dessa dobra por sobreposição. A sonda fornecida registra zero casos nas 303 sobreposições, todas com célula. `app/ponto/services/fechamento.py:278–284` · `app/ponto/services/fechamento.py:330–332` · `app/ponto/services/fechamento.py:394–396` · `app/ponto/services/fechamento.py:423–430` · `app/docs/BACKLOG.md:1551` · `x_aval.txt:1`
- **B3 · PORTA-DO-EXPORT-SEM-BECO.** O POST grava aprovação e trilha antes de montar e validar o TXT. Uma matrícula de 11 dígitos passa pelo filtro numérico e produz uma linha de 44 caracteres, que a validação recusa por retorno normal, sem reversão da aprovação. A dona atua na mesma porta de geração. `app/folha/urls.py:21` · `app/folha/views.py:185–187` · `app/folha/views.py:218–248` · `app/folha/export.py:34–45` · `app/folha/export.py:272–274` · `app/folha/export.py:990–995` · `app/colaboradores/services/cadastro.py:53–60` · `app/docs/CORTES.md:691`
- **B7 · PAUTA-09-TERCEIRO-LADO.** O comando pede `somente_leitura=True` e deixa `calcular_devido=False`. Para empresa entregue e sob a guarda da 09, recebe o próprio gravado como devido e classifica a comparação como `sem_movimento`. A dona já nomeia esse defeito. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114–132` · `app/ponto/services/fechamento.py:39–44` · `app/ponto/services/fechamento.py:627–631` · `app/ponto/services/fechamento.py:766–783` · `app/docs/BACKLOG.md:3345`

**3. BACKLOG fornecido.** As três linhas cumprem o encaminhamento. O69 registra A1 latente, sem construtor e com reabertura só por caso medido. A PORTA põe B3 depois do pouso da HE, com RED pela porta real. A PAUTA assume B7, com RED antes da cura e preservação do gravado. A linha adicional da O317 trata de B1, já destinado no corte anterior. `x_aval.txt:1` · `x_backlog_vivo.txt:1` · `x_backlog_vivo.txt:2` · `x_backlog_vivo.txt:3` · `x_backlog_vivo.txt:4` · `app/docs/CORTES.md:689`

**Pronto do registro.** A cópia mostra a divergência original no topo do RELATO. A marcação `RESPONDIDA` e a abertura do `PROXIMO.md` da PAUTA após o aval ficam **[nao verificado]**. A execução dos REDs, a conferência independente da sonda e a identidade do SHA da cópia também ficam **[nao verificado]**. `app/docs/RELATO.md:5` · `x_aval.txt:1`

## 17/12 15:14 · sessao 4e9892b1374d · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte, conferir os REDs e matar os seis mutantes | onde: app/ponto/motor_calculo_v2.py:2103

A cura está no diff da cópia. O laço mensal reúne os pares pelo dia já atribuído, apura a pausa uma vez e lança o déficit no sucessor do último vão reconhecido. O calculador lê os valores publicados pelo motor, e a releitura os preserva. [app/ponto/motor_calculo_v2.py:2103] [app/ponto/motor_calculo_v2.py:2836] [app/ponto/calculador/alimentacao.py:544] [app/ponto/calculador/periodo.py:747] [nao verificado]

A janela e o modo vêm do DNA quando há célula. A duração em minutos e a flag vêm do tipo de escala do vínculo. Usei a declaração de 30 min como a régua do ajuste aplicável. A comprovação documental do ajuste em produção está [nao verificado]. [app/ponto/management/commands/gerar_celulas.py:104] [app/ponto/juiz_batida.py:175] [app/ponto/motor_calculo_v2.py:2031]

Conferi a sintaxe dos 12 arquivos, a aritmética isolada e a aplicação dos seis diffs com `git apply --check`. A suíte Django, o motivo de cada RED na base, a morte dos mutantes, a lavra do `DiaPago` e o controle `540/0/540` sobre esta cura estão [nao verificado]. O anexo registra esse controle sobre a main. [app/ponto/tests/test_intervalo_pre_assinalado.py:81] [app/ponto/tests/test_intervalo_pre_assinalado.py:134] [app/ponto/tests/test_intervalo_pre_assinalado.py:226] [x_5_pre_requisitos.txt:1] [nao verificado]

LEI-AKITA padrao=Single Writer Principle. [app/docs/LEIS.md:154] [app/ponto/motor_calculo_v2.py:2152]

### Linhas do motor tocadas

- **Na base** `257–260`, inserção após `262`, `914–933`, `936–947`, `2058–2063`, `2065–2068`, `2070–2078`, `2080`, `2082–2084`, inserção após `2659`, `2742–2743`, `3053–3093`, `3198–3205`, `3233–3237`, `3253–3297`, `3509–3550`. [app/ponto/motor_calculo_v2.py:257]
- **Na cópia** `259–265`, `917`, `2030–2032`, `2034–2039`, `2041–2042`, `2045–2175`, `2751–2753`, `2836–2860`, `3170–3174`, `3279–3282`, `3536–3540`. Os pontos adicionais ao censo literal são os atributos em memória de `PeriodoCalculo` e a inicialização da coleta antes do laço. [app/ponto/motor_calculo_v2.py:259] [app/ponto/motor_calculo_v2.py:2751]

### Expectativas vizinhas revisadas

| Teste | Gabarito antigo → novo | [nao verificado]
|---|---|
| 12 h e 13 h sem batida | I `60 → 0` nas duas. HE segue `0` e `60`, respectivamente. [app/ponto/tests/test_he_intra_dobrada.py:60] |
| BUG 100 sem batida | I `>0 → 0`, com devido e desconto de `60`. [app/ponto/tests/test_bug100_intra_da_autoridade.py:128] |
| Pausa fixa no noturno | Noturno de relógio `420 → 360`. [app/ponto/tests/test_noturno_desconta_intervalo.py:57] |
| Dobra noturna dos gêmeos | HE100 noturna `8 → 7 h` no par de 9 h e `9 → 8 h` no de 10 h. A diferença para a pausa batida passa de `1 → 0 h`. [app/ponto/tests/test_v3_dobra_split_noturno_porta.py:85] |
| Dobra 15h–23h, fora da pausa | I `60 → 0`, HE100 `420 → 480 min` e noturno de `60 min`. [app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:180] |
| Dia comum e banco no feriado | No dia comum, I `60 → 0`, T `540 → 480` e HE100 feriado segue `0`. No banco, `T/I/HE100 540/60/480 → 480/0/480`. [app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:188] [app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:199] |
| E3 e controles do vigia | O selo da ausência da flag deu lugar a `D/I=60/0` com `False` e `0/60` com `True`. Os controles que exercitam supressão passaram a declarar `True`. A guarda C8 de dois pares declara `False` e conserva I zero. O V1 com `False` cobra HE100/I de `8/0 h` no `DiaPago`. [app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:152] [app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:232] [app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:379] [app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:544] |

Há uma expectativa antiga de I `60` na bateria O280, fora da lista de arquivos da obra. O efeito na suíte completa está [nao verificado]. [app/ponto/tests/test_o280_bateria_da_lei.py:1656] [nao verificado]

### Mutantes para aplicar separadamente sobre a cura

**2.** Força `True` e elimina o desconto sem batida com `False`. Deve derrubar o caso 12 e o controle de duração. [app/ponto/tests/test_intervalo_pre_assinalado.py:54] [app/ponto/tests/test_intervalo_pre_assinalado.py:66]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2104,4 +2104,5 @@
         """Valora a pausa do dia e entrega seu rateio nos pares que o laço já atribuiu."""
         cadastrado, fonte, janelas, indenizavel = self._cadastro_intervalo_da_jornada(dia, escala, vinculo)
+        indenizavel = True
         internos = [self._intervalos_na_janela(janela[0], janela[1], intervalos)
                     for _, _, janela, intervalos in pares]
```

**3.** Restaura a tolerância de 10 min. Deve zerar indevidamente `30/20 → 10` e `60/50 → 10`, mantendo o controle `60/20 → 40`. [app/ponto/tests/test_intervalo_pre_assinalado.py:81]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2056,4 +2056,6 @@
             return 0, 0
         suprimido = max(0, devido - gozado - desconto_sem_batida)
+        if gozado and suprimido <= TOLERANCIA_INTRA_MIN:
+            return 0, 0
         return suprimido, suprimido
 
```

**4.** Lança a indenização após o primeiro vão e a duplica quando há dois pares sem vão reconhecido. Deve derrubar `0/0/30` e o total diário de `60`. [app/ponto/tests/test_intervalo_pre_assinalado.py:122] [app/ponto/tests/test_intervalo_pre_assinalado.py:134]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2143,9 +2143,13 @@
         )
         # L-131: a pausa interna pertence ao próprio par. O vão entre pares pertence ao sucessor.
-        portador = max((i for i, (dentro, vao) in enumerate(zip(internos, vaos)) if dentro or vao),
+        portador = min((i for i, (dentro, vao) in enumerate(zip(internos, vaos)) if dentro or vao),
                        default=len(pares) - 1)
         medidas[portador].devido = devido
         medidas[portador].suprimido = suprimido
-        medidas[portador].indenizado = indenizado
+        if any(internos) or any(vaos):
+            medidas[portador].indenizado = indenizado
+        else:
+            for medida in medidas:
+                medida.indenizado = indenizado
         return medidas
 
```

**5.** Elimina o desconto da pausa reconhecida em par de até 6 h. Deve trocar `270/60/0` por `330/0/0`. [app/ponto/tests/test_intervalo_pre_assinalado.py:100]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2132,4 +2132,6 @@
             desconto = self._intra_real(pausas) + sem_horario
             desconto_base = self._intra_real(pausas_na_base) + sem_horario_na_base
+            if (s - e).total_seconds() <= 360 * 60 and dentro:
+                desconto = desconto_base = 0
             sem_batida = desconto if descontar_cadastro else 0
             desconto_sem_batida += sem_batida
```

**6.** Troca a fonte diária pelo template nominal e deixa o previsto de `240` ocultar o par de `540`. Deve derrubar o caso 14, a pausa diária de 30 min e a propagação da exceção da fonte. [app/ponto/tests/test_intervalo_pre_assinalado.py:111] [app/ponto/tests/test_intervalo_pre_assinalado.py:156] [app/ponto/tests/test_intervalo_pre_assinalado.py:167]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2037,5 +2037,5 @@
         if cadastrado == 30:
             return cadastrado
-        return max(cadastrado, piso_intervalo_art71(max(previsto or 0, bruto or 0)))
+        return max(cadastrado, piso_intervalo_art71(previsto or bruto or 0))
 
     def _intra_minima(self, quando, bruto_min=None, *, cadastrado=None):
@@ -2103,5 +2103,5 @@
     def _intervalos_da_jornada(self, dia, pares, reconhecidos, escala, vinculo):
         """Valora a pausa do dia e entrega seu rateio nos pares que o laço já atribuiu."""
-        cadastrado, fonte, janelas, indenizavel = self._cadastro_intervalo_da_jornada(dia, escala, vinculo)
+        cadastrado, fonte, janelas, indenizavel = self._cadastro_intervalo_da_jornada(None, escala, None)
         internos = [self._intervalos_na_janela(janela[0], janela[1], intervalos)
                     for _, _, janela, intervalos in pares]
```

**7.** Elimina o desconto por duração e o desconto da interseção da janela. Deve derrubar o desconto sem janela, os recortes de `75` e `30` e o noturno de `360 min`. [app/ponto/tests/test_intervalo_pre_assinalado.py:66] [app/ponto/tests/test_intervalo_pre_assinalado.py:177] [app/ponto/tests/test_intervalo_pre_assinalado.py:195]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2114,5 +2114,5 @@
         tem_batida = any(intervalos for _, _, _, intervalos in pares) or any(vaos)
         descontar_cadastro = not tem_batida and not indenizavel
-        saldo_sem_horario = cadastrado if descontar_cadastro and fonte == 'duracao declarada' else 0
+        saldo_sem_horario = 0
         medidas = []
         bruto = 0
@@ -2123,5 +2123,5 @@
             bruto_base = max(0, (fim_base - e).total_seconds() / 60)
             bruto += bruto_base
-            pausas = self._intervalos_na_janela(e, s, janelas) if descontar_cadastro else dentro
+            pausas = () if descontar_cadastro else dentro
             pausas_na_base = pausas if fim_base == s else self._intervalos_na_janela(e, fim_base, pausas)
             # L-097(b): a pausa da cauda reduz o trabalho. Só o gozo dentro da base abate o mínimo.
```

_3846 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
