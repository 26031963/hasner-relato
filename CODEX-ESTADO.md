# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 17:00** · publicado em **03/12/2026 17:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 17:00 · sessao 18c6d8ea428d · PISTA3-NA-ESTEIRA · leitura · origem=Code

RESUMO: efeito=ainda nao [nao verificado] | proximo=primeira inteira de pouso real pela pista3 com o código de `d7c36fda1` (`app/docs/RELATO.md:148`)

1. **Trilha.** No aceite, a suite imprime `ROTA PISTA: job=<id> sha=<sha>`. Recortes e inteiras pre-opus já usavam essa linha. Na inteira de pouso, a saída distintiva é `ROTA PISTA: fim job=<id> sha=<sha> rc=<rc> certifica_rc=<rc>`, com `rc=0 certifica_rc=0` quando certificada. [bin/suite.sh:566](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/suite.sh:566) · [bin/tests/test_suite_rota_pista.sh:5](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/tests/test_suite_rota_pista.sh:5) · [bin/suite.sh:675](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/suite.sh:675)

   No recorte/pre-opus, recibo inconsistente sai como `ERRO-INFRA PISTA` com rc 71. Um 71 com recibo e log validados pode fechar como `ROTA PISTA: fim job=<id> rc=71 -> 71`. Na borda da fila, `ROTA ESTIMATIVA` preserva o `.5` e manda à VM se passar do limite, inclusive por meio segundo. O diff exato de `a0b0eae83` contra a base está [nao verificado], pois a cópia veio sem histórico Git. [bin/suite.sh:358](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/suite.sh:358) · [bin/suite.sh:631](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/suite.sh:631) · [bin/tests/test_suite_rota_pista.sh:395](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/tests/test_suite_rota_pista.sh:395) · [bin/suite.sh:528](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/suite.sh:528)

2. **Primeira ocorrência após 16:35:49.** A cópia veio sem `logs/`. Arquivo, linha e hora da primeira ocorrência em produção seguem [nao verificado]. O RELATO registra **NO AR SEM EFEITO** às 16:38. Os `r.rc` de FIO-DUP às 16:36 e de SITUACAO às 16:50 encerram jobs relançados às 16:07, antes do pouso. [app/docs/RELATO.md:148](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:148) · [app/docs/RELATO.md:144](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:144) · [app/docs/RELATO.md:137](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:137) · [app/docs/RELATO.md:101](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:101)

3. **Próximo ato.** A próxima inteira real com `--dir <cópia-limpa> --motivo "pouso <OBRA>"` que for aceita pela pista3 usando o código pousado. A `inteira_c4` da ROTA-PISTA-PRIMEIRO consta como pre-opus em voo. A `inteira_pouso2_p2` de INSTRUMENTO-SO-COM-EFEITO consta na pista 2. Qual obra fará primeiro o pouso pela pista3 e a que hora segue [nao verificado]. [bin/suite.sh:31](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/suite.sh:31) · [app/docs/RELATO.md:148](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:148) · [app/docs/RELATO.md:14](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:14) · [app/docs/RELATO.md:10](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:10)

## 03/12 17:00 · sessao f6df32a7e8b7 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO: delta=nao medido | exportada=nao sei | proximo=validar as contagens da sombra e relançar `dia_c1/lanca_sombra.sh` (`app/docs/RELATO.md:126–128,147`)

1. **Dumps de `dia_c3`.** A cópia não contém `logs/ABONO-X-SAIDA-ANTECIPADA/dia_c3/`. O lançador guarda `antes` e `obra` em variáveis e entrega as duas saídas ao comparador por substituição de processo. A existência de arquivos salvos fora da cópia fica [nao verificado]. O anexo registra 28 candidatos e 0 carimbos, sem os valores de `minutos_abonados`. Pares alterados, somas por competência e exportadas no delta ficam [nao verificado]. `lanca_sombra.sh:74–84` · `sonda.err:1`

2. **Comando exato**, na raiz da árvore da sombra que contém os scripts do anexo. Ele gera as duas saídas e chama o comparador existente. `lanca_sombra.sh:2,5–21,74–84`

   ```bash
   bash logs/ABONO-X-SAIDA-ANTECIPADA/dia_c1/lanca_sombra.sh
   ```

   Com o mesmo resultado de `dia_c3`, a guarda volta a rejeitar `(5,0)` onde espera `(5,5)`. Um modo existente que emita o delta nessas condições fica [nao verificado]. A `obra` pula competências entregues e confere os hashes de `DiaPago` e `FechamentoMensal` das exportadas após a coleta. `sonda.err:1` · `app/docs/RELATO.md:126–128,147` · `logs/sombra/abono_dia1_obra.py:40–66,125–128`

3. **Veredito — sim, o delta mede a variação do abono entre as duas coletas.** O `DiaPago` recebe os minutos por dia e o `FechamentoMensal` soma o mesmo mapa. No fluxo comum, uma ata divergente entra em `lavrados` e segue ao `save`. Se os 28 pares passaram pela guarda anterior à lavra ou chegaram ao carimbo sem campos alterados fica [nao verificado]. `app/ponto/services/dia_pago.py:316–323` · `app/ponto/services/fechamento.py:1181–1183` · `app/ponto/services/cartorio.py:1443–1449,1905–1913,1930–1932` · `app/ponto/portas/celula.py:1086–1104,1127–1142,1226–1239`

## 03/12 16:59 · sessao 3bbc170ab5d9 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 16:59 · sessao 8d8b9e2eb2a4 · SITUACAO-LEITOR-CRU · construtor · origem=Code

O piso I6s passou a usar `esta_desligado`. Entre as perguntas sem célula, ele conta as de colaborador desligado ou sem vínculo que cubra a data. [auditar_invariantes_chamados.py:363](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/management/commands/auditar_invariantes_chamados.py:363) [nao verificado]

Na base, o teste com data fixa falhou para afastado e férias com vínculo vigente. Com a cura, os cinco testes locais passaram, incluindo os casos de desligado e de ativo sem vínculo. [test_auditor_desligamento.py:70](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_auditor_desligamento.py:70) · [r.md:31](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:31) [nao verificado]

- **Mutante A** restaura `!= 'ativo'`. O teste falha porque afastado e férias voltam a contar. [r.md:16](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:16) [nao verificado]
- **Mutante B** usa apenas `situacao == 'desligado'`. O teste falha porque o ativo sem vínculo deixa de contar. [r.md:22](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:22) [nao verificado]

A cobertura do I6s ficou no teste comportamental. Estender o selo exigiria rastrear o contador entre o retorno da função auxiliar e a linha do relatório. A mensagem de commit e o censo da LEI-AKITA estão no `r.md`. [r.md:7](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:7) · [r.md:38](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:38) [nao verificado]

Suíte integral, certificação pelo Code, verificação pelo Opus e impacto em produção [nao verificado]. [nao verificado]

## 03/12 16:56 · sessao 86cbfe55e527 · FIO-DUP · construtor · origem=Code

RESUMO — Removi a guarda externa dos dois fechos FIO-DUP. Ambos chamam `reconciliar` pela pauta, e a guarda de conversa continua restrita a `disputa_supervisao`. `condicao_do_ato` ficou sem chamadores na cópia. `app/ponto/services/cartorio.py:1706-1723` · `app/chamados/models.py:713-750` · `app/chamados/services/fecho_runtime.py:146-174`

O `rc` da sondagem vem da execução em memória dos dois ramos e do gate, com dublês para o ORM. A suíte ORM ficou pendente pela proibição de acesso a banco nesta volta. O RED-CERTO dos testes Django segue [nao verificado]. `app/config/settings/ci.py:6-16`

| item | sitio | RED | rc |
|---|---|---|---|
| FIO-DUP `x` | `app/ponto/services/cartorio.py:1706` | `Ausencia` ficou viva em c8 e fechou em c9. O mutante de `x` restaurou a recusa. `app/ponto/tests/test_fechar3_troca_escala_gate.py:463` | Sonda `1 → 0`, mutante `1` |
| FIO-DUP-C8 `y` | `app/ponto/services/cartorio.py:1722` | O irmão `Ausencia` ficou vivo em c8 e fechou em c9. O mutante de `y` restaurou a recusa. `app/ponto/tests/test_fechar3_troca_escala_gate.py:477` | Sonda `1 → 0`, mutante `1` |
| Espelhos da c7 | `app/ponto/tests/test_fechar3_troca_escala_gate.py:495` e `:528` | O pai ficou vivo nos dois ramos em c8 e c9. Sem a guarda, fechou. Sem o filtro de categoria, o `reconciliar` direto de `Ausencia` foi recusado. `app/chamados/models.py:721-750` | Espelhos na sonda `0 → 0`, mutantes `1` |
| Selos sem banco | `app/chamados/tests/test_e4b_c12_selo.py:21` · `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:19` · `app/ponto/tests/test_os6_turno_aberto_saida.py:90` | 24 testes passaram. O manifesto atualiza o texto das chamadas S37 e S38. `app/chamados/tests/e4b_c12_sitios.json:294-307` | `0` |
| Catraca O168 | `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:169` | 9 testes passaram com `unittest.TestCase` no lugar de `SimpleTestCase`, em memória. | `0` |
| Suíte ORM | `app/ponto/tests/test_fechar3_troca_escala_gate.py:30` · `app/chamados/tests/test_laco_hx_x_bug31.py:45` · `app/chamados/tests/test_fio_disputa_resolvido.py:22` · `app/ponto/tests/test_selo_chokepoint_escrita.py:322` | Inclui os dois REDs novos e os dois REDs da c7. | [nao verificado] |
| Compilação e lint | `app/ponto/services/cartorio.py:1690` · `app/ponto/tests/test_fechar3_troca_escala_gate.py:436` | `py_compile` em memória e Ruff `--no-cache` passaram nos dois arquivos Python alterados. | `0` |

As descrições da guarda externa da c8 ficaram desatualizadas com a remoção. `app/chamados/juizes.py:2717-2719` · `app/docs/JUIZES.md:113`

```json
[
  {
    "nome": "repor_guarda_sem_filtro_em_x",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "Em 1706-1707, a chamada termina com ato=x.reconciliar.",
    "depois": "Reinsira a função _liberar_fecho_fio_dup de eb11c4691:app/ponto/services/cartorio.py:1690-1702 antes de _tem_resposta_do_colab. Passe condicao_do_ato=_liberar_fecho_fio_dup somente na chamada de x.",
    "deve_cair": "test_RED_fio_dup_c9_fecha_ausencia_com_resposta_so_na_origem, no contador esperado 1. app/ponto/tests/test_fechar3_troca_escala_gate.py:472"
  },
  {
    "nome": "repor_guarda_sem_filtro_em_y",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "Em 1722-1723, a chamada termina com ato=y.reconciliar.",
    "depois": "Reinsira a função _liberar_fecho_fio_dup de eb11c4691:app/ponto/services/cartorio.py:1690-1702 antes de _tem_resposta_do_colab. Passe condicao_do_ato=_liberar_fecho_fio_dup somente na chamada de y.",
    "deve_cair": "test_RED_fio_dup_c9_fecha_irmao_ausencia_com_resposta_so_na_origem, no contador esperado 1. app/ponto/tests/test_fechar3_troca_escala_gate.py:487"
  },
  {
    "nome": "remover_filtro_de_categoria_do_gate",
    "arquivo": "app/chamados/models.py",
    "antes": "if not self.pk or self.categoria != 'disputa_supervisao':",
    "depois": "if not self.pk:",
    "deve_cair": "test_RED_fio_dup_preserva_resposta_sem_veredito_so_na_origem, no assertTrue do reconciliar direto de Ausencia. app/ponto/tests/test_fechar3_troca_escala_gate.py:511"
  },
  {
    "nome": "pular_guarda_do_pai",
    "arquivo": "app/chamados/models.py",
    "antes": "if not self._gate_conversa_do_pai(registrar=registrar, perguntas=perguntas, **corte):",
    "depois": "if False:",
    "deve_cair": "Os dois REDs da c7, no contador esperado 0 para o pai. app/ponto/tests/test_fechar3_troca_escala_gate.py:520 e :545"
  }
]
```

```text
FIO-DUP c9: restringe a guarda de conversa ao gate do pai

OBRA: FIO-DUP

Remove a condição externa dos dois fechos do cartório.
app/ponto/services/cartorio.py:1706 e :1722

Cobre o fecho de Ausencia e a retenção de disputa_supervisao com
resposta sem veredito cujo destino é outro chamado.
app/ponto/tests/test_fechar3_troca_escala_gate.py:463-548

LEI-AKITA: origem=app/ponto/supra_juiz.py:561, testemunha=app/chamados/models.py:721-750, RED=app/ponto/tests/test_fechar3_troca_escala_gate.py:463-548, quem-mais-le=app/ponto/supra_juiz.py:588, juizes novos=0, padrao=juiz unico
```

## 03/12 16:55 · sessao a5c9282ea5de · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO: zero=nao sei | prova=sonda.err:1 | proximo=conferir o delta diário e mensal de abono no comparador existente

1. **O que foi contado.** No modo `--abono-parcial` descrito pelo tri_c4, o DRY lista os pares `(id, dia)` com `minutos_abonados > 0` na grade. O critério da lista se esgota nesse valor. A comparação com a ata gravada ocorre em `lavrar_veredito`. O APPLY conta o retorno não vazio de `carimbar`, que grava quando há campos lavrados ou quando o carimbo está ausente ou mudou. O roteiro confere essa contagem contra os pares observados e só depois desfaz a transação. O resultado foi **28 candidatos e 0 carimbos**. `r.md:3,7` · `logs/sombra/abono_dia1_obra.py:64–104,127–140` · `app/ponto/portas/celula.py:1086–1104,1226–1239` · `sonda.err:1`

2. **O que pode ter rodado antes.** No trecho visível da corrida, o lançador chama o dump `antes` e depois a `obra`, que faz DRY → APPLY. A execução interna do dump e uma gravação anterior dos mesmos 28 pares ficam [nao verificado]. O `sonda.err` de `dia_c3` traz as contagens, sem o histórico das atas. `lanca_sombra.sh:74–84` · `logs/sombra/abono_dia1_obra.py:20,114–140` · `dia_c3/sonda.err:1`

   O cron da sombra encadeia `--refazer && --bloco`. O `--refazer` restaura as linhas do dump, que podem trazer `ata`, `julgada_em` e `impressao` de prod. O `--bloco` executa `processar_cartorio --apply` por empresa no banco da sombra. No fluxo da cópia, é o bloco que publica o `SOMBRA_STATUS=OK` exigido pelo lançador. Isso sustenta uma passada anterior do Cartório no fluxo normal. Quais dos 28 pares ela julgou, e se suas atas já eram iguais às calculadas no APPLY medido, ficam [nao verificado]. `app/config/crons.py:350–352,616,1951–1965` · `bin/sombra.sh:236–260,302–305,378–406` · `app/escala/models.py:1756–1757,1791` · `lanca_sombra.sh:25–35`

3. **Medida da cura e caminho do save.** Se as atas já estavam iguais, a medida é o delta de `minutos_abonados` entre `antes` e `obra`, por `(id, dia)` no `DiaPago` e no total mensal por ID e competência no `FechamentoMensal`, usando a coleta e o comparador existentes. O delta desta corrida fica [nao verificado]. `logs/sombra/abono_dia1_obra.py:127–142` · `r.md:9` · `app/ponto/services/dia_pago.py:316–323` · `app/ponto/services/fechamento.py:1181–1183`

   Se havia ata divergente, o ponto exato da perda fica [nao verificado]. Na cópia, ao receber uma ata diferente, `lavrar_veredito` inclui `ata` nos campos alterados e `carimbar` passa esses campos ao `save`. A cópia local expõe o comando comum, sem a opção `--abono-parcial` descrita no tri_c4. A execução desse ramo na corrida é sustentada pelo anexo, e o módulo efetivamente importado fica [nao verificado]. `app/ponto/portas/celula.py:994–1002,1086–1104,1127–1142,1226–1239` · `app/ponto/management/commands/processar_cartorio.py:25–31` · `r.md:3–5`

## 03/12 16:52 · sessao aa3f6d6b09e0 · TELA-VOLTA-AO-CONTEXTO · construtor · origem=Code

Migrei **12 das 70 portas** para `resposta_acao`, incluindo as 11 com validação insuficiente no censo. A porta valida o destino e recompõe colaborador, período, filtros, âncora e posição na rota padrão quando o destino é recusado. O `r.md` nomeia as **58 pendências** com arquivo e linha. A catraca AST permite até **47 exceções HTTP**, por identidade de view. [respostas.py:38](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/core/respostas.py:38) · [r.md:107](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/r.md:107) · [selo AST:167](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/core/tests/test_selo_volta_ao_contexto.py:167)

**RED local.** O selo AST na base deu **rc 1**, com 1 teste e 1 falha pelas saídas fora do contrato. Na cópia, deu **rc 0**, com 1 teste. Os dois mutantes de desvio, um em ramo irmão e outro em serviço delegado, deram **rc 1** cada, com 1 falha de asserção. O parser da cópia aceitou a forma do `CENSO`. [r.md:5](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/r.md:5) · [r.md:182](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/r.md:182) [nao verificado]

**Recorte `--only "core chamados ponto"`.** Pré-checagem local **rc 1**, com **0 testes Django executados**, por ausência de `django.core`. O teste de navegador deu **rc 1** na pré-condição de Chromium. A suíte da pista, os cliques, os demais mutantes, a identidade Git da cópia e a certificação pelo Code e pelo opus ficam **[nao verificado]**. [r.md:185](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/r.md:185) [nao verificado]

**Commit pendente** pela proibição expressa no brief. A mensagem para `-F` está no `r.md`, com `LEI-AKITA: padrao=Single Writer Principle` e `OBRA: TELA-VOLTA-AO-CONTEXTO`. [r.md:191](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/r.md:191) · [GLOSSARIO.md:12](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/docs/GLOSSARIO.md:12) [nao verificado]

As 20 âncoras abaixo foram conferidas como únicas. Os dois mutantes do selo AST foram executados em memória. A execução dos demais fica **[nao verificado]**. [r.md:201](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/r.md:201)

```json MUTANTES
[
  {"arquivo":"app/core/respostas.py","ancora":"allowed_hosts={request.get_host()}","troca":"allowed_hosts={urlsplit(alvo).netloc}","teste":"test_host_externo_cai_no_padrao"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"and not alvo.replace('\\\\', '/').startswith('//')","troca":"and True","teste":"test_url_sem_esquema_cai_no_padrao_mesmo_no_host_proprio"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"and url_has_allowed_host_and_scheme(\n            alvo, allowed_hosts={request.get_host()}, require_https=request.is_secure(),\n        )","troca":"and True","teste":["test_javascript_cai_no_padrao_da_resposta_e_do_link","test_outro_esquema_cai_no_padrao"]}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"require_https=request.is_secure()","troca":"require_https=False","teste":"test_https_nao_volta_para_http"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"origem = dados.get('destino', '') if candidato is None else candidato","troca":"origem = request.path if candidato is None else candidato","teste":"test_origem_e_contexto_sobrevivem_ao_post"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"query[nome_colab] = dados['colab']","troca":"pass","teste":"test_origem_e_contexto_sobrevivem_ao_post"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"for chave in ('mes', 'ano', 'competencia'):","troca":"for chave in ():","teste":"test_origem_e_contexto_sobrevivem_ao_post"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"query.update(_parametros_url(dados.get('filtros', '')))","troca":"pass","teste":"test_origem_e_contexto_sobrevivem_ao_post"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"fragment=dados.get('ancora') or url.fragment","troca":"fragment=url.fragment","teste":"test_origem_e_contexto_sobrevivem_ao_post"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"query[_POSICAO_VOLTA] = dados['posicao']","troca":"pass","teste":"test_origem_e_contexto_sobrevivem_ao_post"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"    url = urlsplit(destino)","troca":"    if not permitida:\n        dados = {}\n    url = urlsplit(destino)","teste":"test_recusa_recompoe_contexto_no_fallback"}, [nao verificado]
  {"arquivo":"app/ponto/views.py","ancora":"'contexto_volta': contexto_volta(request)","troca":"'contexto_volta': ''","teste":"test_previa_repassa_contexto_ate_confirmacao"}, [nao verificado]
  {"arquivo":"app/templates/core/_posicao_volta.html","ancora":"if (contexto !== null) evento.formData.set(nome, contexto);","troca":"void contexto;","teste":"test_envio_nativo_e_programatico_preservam_o_recorte_e_o_scroll"}, [nao verificado]
  {"arquivo":"app/templates/core/_posicao_volta.html","ancora":"if (contexto !== null) evento.detail.parameters[nome] = contexto;","troca":"void contexto;","teste":"test_envio_nativo_e_programatico_preservam_o_recorte_e_o_scroll"}, [nao verificado]
  {"arquivo":"app/templates/core/_posicao_volta.html","ancora":"requestAnimationFrame(restaurarPosicao);","troca":"requestAnimationFrame(function(){});","teste":"test_envio_nativo_e_programatico_preservam_o_recorte_e_o_scroll"}, [nao verificado]
  {"arquivo":"app/chamados/views.py","ancora":"return resposta_acao(request, ok=r['ok'], msg=r['msg'], volta_padrao=volta_padrao)","troca":"return redirect(volta_padrao)","teste":"test_catraca_por_identidade_e_ramo"}, [nao verificado]
  {"arquivo":"app/chamados/services/acoes_chamado.py","ancora":"    return resp('aviso', 'Nada a enviar.')","troca":"    from django.shortcuts import redirect\n    return redirect('/')","teste":"test_catraca_por_identidade_e_ramo"}, [nao verificado]
  {"arquivo":"app/core/portas_da_tela.py","ancora":"verbos = {'POST', 'DELETE'}","troca":"verbos = {'POST'}","teste":"test_censo_inclui_as_75_identidades"}, [nao verificado]
  {"arquivo":"app/core/portas_da_tela.py","ancora":"if _e_post(fonte, funcao, vistos | {alvo, delegado}):","troca":"if False:","teste":"test_censo_inclui_as_75_identidades"}, [nao verificado]
  {"arquivo":"app/core/portas_da_tela.py","ancora":"no.id.lstrip('_') == 'require_POST'","troca":"no.id == 'require_POST'","teste":"test_censo_inclui_as_75_identidades"} [nao verificado]
]
```

## 03/12 16:48 · sessao 17162a5d9021 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO: causa=c | onde=app/ponto/services/cartorio.py:1944 | correcao=produto corrigir o APPLY se ele deixar de gravar uma ata divergente [nao verificado]

**O APPLY terminou com zero carimbos.** O roteiro chama `processar_cartorio --empresa ID --abono-parcial MES ANO --apply` e registra cada par `(colaborador, dia)` cujo `carimbar` devolve campos gravados. O Cartório incrementa `carimbadas` pelo mesmo retorno. O produtor só publica o lote se as duas contagens coincidirem. Isso localiza o zero no APPLY. `logs/sombra/abono_dia1_obra.py:64–104` · `app/ponto/management/commands/processar_cartorio.py:27–33,46–59,91–103` · `app/ponto/services/cartorio.py:1359–1365,1942–1946` · `dia_c3/sonda.err:1`

**A árvore selecionada para `obra` é `a558b474`.** O lançador exige esse HEAD e monta seu `app` em `/app`. Conferi que o comando, o serviço do Cartório, a porta da célula e a grade são idênticos nas cópias de `a558b474` e `d50207bfa`. O módulo efetivamente importado na corrida fica [nao verificado]. `lanca_sombra.sh:12–18,70–74,82` · `app/ponto/management/commands/processar_cartorio.py:91–103` · `app/ponto/services/cartorio.py:1208–1223` · `app/ponto/portas/celula.py:1218–1239` · `app/escala/utils.py:2145–2161`

**O zero é comprovado. O defeito de produto fica [nao verificado].** O DRY lista qualquer abono positivo na grade. O APPLY grava quando há mudança na ata ou no carimbo. Em memória, reproduzi `1 candidato, 1 carimbo` na primeira passada e `1 candidato, 0 carimbos` na repetição. O anexo não traz as atas nem os carimbos anteriores dos 28 candidatos, então falta saber se havia mudança a gravar. `app/ponto/services/cartorio.py:1215–1223` · `app/ponto/portas/celula.py:1086–1104,1112–1135,1226–1239` · `app/ponto/tests/test_relavra_abono_parcial.py:144–162,182–187` · `dia_c3/sonda.err:1`

**Correção mínima, se confirmada a divergência:** corrigir o ponto em que a ata nova deixa de chegar à gravação. O contrato existente já prevê que `lavrar_veredito` devolva `ata` entre os campos alterados e que `carimbar` a persista no mesmo save. O trecho que falhou nessa corrida fica [nao verificado]. A guarda deve continuar exigindo as contagens originais e o delta mensal. `app/ponto/services/cartorio.py:1919–1946` · `app/ponto/portas/celula.py:1086–1104,1127–1135,1236–1239` · `compara_dia.py:11–17,52–60,90–92`

## 03/12 16:47 · sessao 4b72daa8b81e · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 16:46 · sessao 40cc9f3cdee3 · FIO-DUP · leitura · origem=Code

RESUMO: outra categoria alcancavel=sim | fecho muda vs base=sim | correcao=app/ponto/services/cartorio.py:1690,1721,1737

**1. Alcance de `x` e `y`.** O cartório seleciona chamados do colaborador por `modulo_origem ∈ FURO_MODULES`, agrupa pela data declarada no contexto e guarda os que têm status em `VIVOS`. `categoria` é um campo de texto independente, sem filtro nesses dois fechos. Assim, os rótulos abaixo são exemplos admitidos, e o conjunto fechado é o de **módulos**. `app/ponto/services/cartorio.py:145-156,1353,1388-1389,1418` · `app/chamados/models.py:55-59`

| Fecho | Filtro de admissão |
|---|---|
| `x` — FIO-DUP | Admite `batida_ausente`, `turno_aberto`, `intervalo_pendente` e `entrada_bloqueada_turno_aberto`. Exige pelo menos uma pergunta de destino, todas sem fio vivo, sem resposta do colaborador e com `VIA_DUPLICATA`. `app/chamados/catalogo/furo_modulos.py:15-16` · `app/ponto/services/cartorio.py:1711-1721` |
| `y` — FIO-DUP-C8 | Entra se o fecho de `x` falha e o juiz C8 escolhe `x` como a cobrança viva do dia. `y` tem de ser outro chamado vivo, sem resposta nas perguntas de destino. A interseção com `CALADOS_POR_ISENCAO` admite `batida_ausente`, `turno_aberto` e `intervalo_pendente`. `app/ponto/services/cartorio.py:1725-1737` · `app/chamados/catalogo/furo_modulos.py:15-16` · `app/chamados/catalogo/modulos.py:235-241` |

Nos dois ramos, os pares documentados incluem `Ausencia` / `batida_ausente`, `turno_aberto` / `turno_aberto` e `intervalo_ausente` / `intervalo_pendente`. Para `x`, `entrada_bloqueada_turno_aberto` também usa a categoria `turno_aberto` e só entra se houver `data_turno` no contexto. `app/ponto/management/commands/detectar_ausencias.py:694-707` · `app/ponto/management/commands/processar_alertas_turno.py:335-350` · `app/chamados/tests/test_fio_intervalo.py:53-60` · `app/ponto/views.py:310-320` · `app/chamados/catalogo/modulos.py:173-183`

**2. Contraexemplo concreto nos dois fechos.** Use um chamado vivo `Ausencia` / `batida_ausente`. Vincule a ele uma disputa de origem com uma pergunta `P` cujo `chamado_destino` é **outro** chamado. Na leitura vigente, `P` tem `respondida_em` preenchido, texto `08:00`, `validada_em=None` e `materializada_em=None`. A isenção do laço lê as perguntas de destino do candidato e deixa passar. A condição da c8 inclui também a origem, recebe `[P.pk]` de `perguntas_que_seguram_csf` e retorna `False` antes de executar `reconciliar`. `app/ponto/tests/test_fechar3_troca_escala_gate.py:285-290,392-404` · `app/ponto/services/cartorio.py:1690-1719,1731-1737` · `app/chamados/models.py:368-376,2071-2079` · `app/ponto/supra_juiz.py:561-575` · `app/chamados/services/fecho_runtime.py:168-178`

- **Para `x`**, deixe como única pergunta de destino uma duplicata materializada e use a célula `justificado/admin` para regularizar a premissa. O teste registra que, com `P` já presente, `x.reconciliar()` retorna `True`, enquanto o cartório da c8 recusa. `app/ponto/tests/test_fechar3_troca_escala_gate.py:296-302,442-471`
- **Para `y`**, use `x` como sobrevivente com uma duplicata materializada. Deixe `y` sem perguntas de destino e vincule a ele uma justificativa aprovada do dia anterior, que regulariza sua premissa. Com `P` só na origem de `y`, a c8 recusa a tentativa de fechar o irmão. `app/ponto/tests/test_fechar3_troca_escala_gate.py:475-506`

Na **base `c4b20682b`**, os dois sítios executam `reconciliar` sem a condição extra. A guarda de conversa libera `Ausencia`, e a guarda de pergunta viva deixa `P` fora porque ela aponta para outro destino. Com as premissas acima satisfeitas, os dois candidatos fecham. `c4b20682b:app/ponto/services/cartorio.py:1706,1721` · `c4b20682b:app/chamados/models.py:355-373,400-411,678-683,709-720,743-746,812-813`

**3. Correção mínima.** Remover `_liberar_fecho_fio_dup` e o argumento `condicao_do_ato` dos dois sítios, mantendo `transicionar_com_pauta(..., ato=x.reconciliar)` e o equivalente para `y`. Dentro de `reconciliar`, `_gate_conversa_do_pai` já restringe a guarda a `categoria == 'disputa_supervisao'` e consulta `perguntas_que_seguram_csf` sob a trava do gate. A correção reutiliza o predicado existente por remoção de código. `app/ponto/services/cartorio.py:1690-1702,1720-1721,1736-1737` · `app/chamados/models.py:680-685,702-724,734-750`

Execução dos testes [nao verificado]. [nao verificado]

## 03/12 16:46 · sessao e8775b5fef7f · - · - · origem=Ronald (tmux)

RESUMO: outra categoria alcancavel=sim | fecho muda vs base=sim | correcao=app/ponto/services/cartorio.py:1690,1721,1737

1. Ambos vêm dos chamados vivos do colaborador agrupados pela data do contexto. Para `x`, o cartório aceita os módulos `batida_ausente`, `turno_aberto`, `intervalo_pendente` e `entrada_bloqueada_turno_aberto`. Para `y`, a interseção com `CALADOS_POR_ISENCAO` admite os três primeiros. São filtros de módulo, enquanto `categoria` é um campo de texto independente. As categorias usuais nesses módulos são `Ausencia`, `turno_aberto` e `intervalo_ausente` no legado. Os pais de disputa emitidos normalmente usam os módulos `disputa_supervisao` ou `disputa_supervisao_manual`, fora da lista. `app/ponto/services/cartorio.py:141-156,1353,1387-1389,1418,1711-1737`, `app/chamados/catalogo/furo_modulos.py:15-16`, `app/chamados/catalogo/modulos.py:235-241`, `app/chamados/models.py:55-59`, `app/ponto/management/commands/detectar_ausencias.py:694-707`, `app/ponto/management/commands/processar_alertas_turno.py:335-349`, `app/ponto/views.py:310-320`, `fb8acf957^:app/ponto/management/commands/detectar_intervalo_ausente.py:176-181`, `app/chamados/services/disputa_emissao.py:582-585,1117-1122`.

2. Os testes trazem os dois contraexemplos. O `x` de categoria `Ausencia` tem uma duplicata materializada e premissa regularizada. O `y`, de mesma categoria, tem justificativa aprovada, nenhum destino próprio e um `x` mais novo que permanece vivo. Em cada caso, acrescente uma disputa cujo `chamado` é o candidato e cuja pergunta tem como `chamado_destino` outro chamado, com instante de resposta e texto `08:00`, sem validação ou materialização. A pergunta fica fora de `perguntas_que_resolvem`, entra em `_ancoradas(incluir_origem=True)` e o juiz devolve seu PK. Na base, os dois atos passam direto a `reconciliar` e o gate de conversa libera outras categorias. Na c8, o callback registra a recusa e impede o ato. `app/ponto/tests/test_fechar3_troca_escala_gate.py:285-302,392-404,436-473,475-504`, `app/chamados/models.py:368-376,2071-2079`, `app/ponto/supra_juiz.py:572-575`, `c4b20682b:app/ponto/services/cartorio.py:1706,1721`, `c4b20682b:app/chamados/models.py:743-746`, `app/ponto/services/cartorio.py:1694-1702`, `app/chamados/services/fecho_runtime.py:168-178`.

3. Remover o callback local e seus dois argumentos mantém `ato=x.reconciliar` e `ato=y.reconciliar`. `reconciliar` recarrega e trava, julga a premissa e chama `_gate_conversa_do_pai`, que já aplica o filtro de categoria e lê o juiz em um único lugar. Se for requisito manter o callback, a alternativa localizada é delegar seu teste de conversa a `chamado._gate_conversa_do_pai(registrar=True)` após a checagem de status, com a desvantagem de antecipar a guarda e repeti-la para o pai liberado. `app/ponto/services/cartorio.py:1690-1702,1721,1737`, `app/chamados/models.py:681-686,703-724,734-750,766-786`.

## 03/12 16:45 · sessao e4d2fc855e57 · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO: c22 corrigiu dez números em dois registros. Os três módulos passaram, com 51 testes e `rc 0`. O censo encontrou 55 sítios na porta e zero escritores novos. `app/chamados/tests/e4b_c12_ast.py:18`, `app/chamados/tests/e4b_c12_verificar.py:138`, `app/core/tests/test_medida_turno_do_par.py:262`.

Antes de gravar, comparei por AST os métodos e as chamadas com `dc4b9867d3`. Cada sítio manteve o mesmo método, chamada e argumentos. No censo da catraca sobre `c17149aa5`, a única divergência de linha foi a ocorrência B1 de `api_bater_ponto`. `app/chamados/tests/e4b_c12_ast.py:221`, `app/core/tests/test_medida_turno_do_par.py:565`.

| Item | Sítio | Linha antes → depois | Prova | rc |
|---|---|---:|---|---:|
| 1+2 | `ChamadoColaborador.transicionar` | 211 → 212 | `self._aplicar(novo_status, user=user)` em `app/chamados/models.py:212` | 0 |
| 1+2 | `ChamadoColaborador._gravar_estado` | 312 → 313 | `self.save(update_fields=campos)` em `app/chamados/models.py:313` | 0 |
| 1+2 | `ChamadoColaborador._aplicar` | 476 → 477 | `self._gravar_estado` com via `TRANSICAO_HUMANA` em `app/chamados/models.py:477` | 0 |
| 1+2 | `ChamadoColaborador.reconciliar` | 682 → 683 | `self._gravar_estado` com via `RECONCILIAR` em `app/chamados/models.py:683` | 0 |
| 1+2 | `ChamadoColaborador.cancelar` | 862 → 863 | `self._gravar_estado` com via `CANCELAR` em `app/chamados/models.py:863` | 0 |
| 1+2 | `ChamadoColaborador.analisar` | 880 → 881 | `self._gravar_estado(_d.novo_estado)` em `app/chamados/models.py:881` | 0 |
| 1+2 | `ChamadoColaborador.reabrir` | 1516 → 1517 | `self._gravar_estado(_d.novo_estado)` em `app/chamados/models.py:1517` | 0 |
| 1+2 | `ChamadoColaborador.encerrar` | 1792 → 1793 | `self._gravar_estado` com via `ENCERRAR` em `app/chamados/models.py:1793` | 0 |
| 1+2 | `ChamadoColaborador.encerrar_por_competencia_trancada` | 1812 → 1813 | `self._gravar_estado` com `VIA_COMPETENCIA_TRANCADA` em `app/chamados/models.py:1813` | 0 |
| 3 | `api_bater_ponto`, B1 | 719 → 721 | `_tzc9.localdate(batida.timestamp)` em `app/api/views.py:721` | 0 |

- `test_e4b_c12_selo` passou com 11 testes. `app/chamados/tests/test_e4b_c12_selo.py:22`.
- `test_e4b_c12_base_sitio_mudou` passou com 5 testes. `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:19`.
- `test_medida_turno_do_par` passou com 35 testes. Como `django.test` estava indisponível, usei em memória a substituição por `unittest.TestCase` que o repositório usa nos testes estruturais. A execução com Django fica [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:503`, `app/ponto/tests/feriado_um_juiz_mutantes.py:633`.

**RED e mutante.** Antes da edição, os três testes-alvo saíram com `rc 1`. Depois da correção, o mutante restaurou em memória os nove números antigos de `CORPO` e o `[719]` de `LINHAS_REGISTRADAS`. Voltaram as mesmas 11 falhas de asserção, com `rc 1`: nove subtestes de escritor, uma falha em `outros` e uma na igualdade de linhas da catraca. `app/chamados/tests/test_e4b_c12_selo.py:32`, `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:57`, `app/core/tests/test_medida_turno_do_par.py:565`.

O diff está na WT. A proibição expressa de `git commit` no brief deixa o commit pendente. [nao verificado]

```text
OBRA: E4C-F5-82-FALTA

c22: atualiza as linhas registradas pelos selos C12 e B1

LEI-AKITA (origem=registro de linha dos selos, testemunha=censo AST dos selos, RED=tri21 classes 1-3, quem-mais-le=app/chamados/tests/e4b_c12_ast.py:223 + app/chamados/tests/test_e4b_c12_selo.py:6 + app/core/tests/test_medida_turno_do_par.py:565 + app/ponto/tests/feriado_um_juiz_mutantes.py:641, juizes novos=0, padrao=n/a (instrumento))
```

## 03/12 16:44 · sessao eea6f96fbd62 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO: causa=d | onde=lanca_sombra.sh:82 | proximo=conferir a chamada e a contagem em abono_dia1_obra.py [nao verificado]

**1. Origem do zero.** A guarda recebeu zero pares distintos em `cartorio[].relavrados` nos nove lotes. Ela só lê esse campo do JSON e conta os pares. Quem produz o JSON da fase `obra` é `logs/sombra/abono_dia1_obra.py`, cujo conteúdo não está nos anexos nem nas cópias consultadas. Por isso, `d` indica **causa do zero indeterminada**. O dado disponível não distingue erro de contagem **(b)** de ausência de escrita durante o ensaio **(c)**. `dia_c3/sonda.err:1` · `compara_dia.py:37–60` · `lanca_sombra.sh:53–57,71,82` · [nao verificado]

O lançador exige `a558b474…` e monta o `app` dessa árvore em `/app`. A cópia desse SHA tem o mesmo código de relavra que a de `d50207bf…`, incluindo `--abono-parcial MES ANO`. A diferença de SHA, por si só, não sustenta **(a)**. O módulo efetivamente importado na corrida fica [nao verificado]. `lanca_sombra.sh:12–18,70–74` · `app/ponto/management/commands/processar_cartorio.py:27–59,91–103` nas duas cópias.

**2. Correção mínima proposta no roteiro da sonda.** No produtor de `relavrados`, conferir que a rodada de escrita usa `--apply` e coletar os pares `(id, dia)` com escrita confirmada em `CelulaDia`, por exemplo comparando `julgada_em` antes e depois do ato, antes de eventual rollback. As linhas por dia com `minutos_abonados=` saem apenas no DRY. No apply, o Cartório grava a ata e o carimbo quando há mudança, e a repetição idempotente pode gravar zero. Manter `CONTAGENS_DIFF22` e o esperado `(5,5)`. O ajuste exato no produtor e o resultado de uma nova rodada ficam [nao verificado]. `app/ponto/management/commands/processar_cartorio.py:27–33,91–103` · `app/ponto/services/cartorio.py:1215–1223,1919–1946` · `app/ponto/portas/celula.py:1218–1239` · `compara_dia.py:11–17,52–60`

## 03/12 16:44 · sessao 02e7dee6255d · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: 13 linhas com delta (dono_frota3=13) | 8 ids | exportada: nao | sem motivo: 2 | proximo: opus final

As 13 chaves coincidem com `dono_frota3`, com zero faltantes, zero excedentes e zero duplicatas. São **3 competências tocadas**: 10/2026 (1 delta), 11/2026 (11) e 12/2026 (1). Classes preservadas: A=2, B=6, C=5. As referências a `saida_p*.txt` vêm dos trechos reproduzidos nas partes fornecidas. [dono_frota3/r.md:1–17, anexo] [p1/r.md:1–7, anexo] [p2/r.md:1–25, anexo] [p3/r.md:1–23, anexo]

| ID colab | Competência | Rubrica | Antes | Depois | Delta | Classe | Motivo pela regra | Exportada |
|---:|:---:|---|---:|---:|---:|:---:|---|:---:|
| 297 | 10/2026 | `horas_reflexo_dsr` | 0,8367 h | 0,6529 h | −0,1838 h | A | O dia publicado da jornada define a semana das extras e os dias trabalhados no divisor. A p1 relata os mesmos pares e dias publicados nos dois lados e nenhum par retido pelo filtro. A causa da queda fica [nao verificado]. [dono_frota3/r.md:7] [saida_p1.txt:5, citado na p1] [app/ponto/motor_calculo_v2.py:2850–2874] | não* | [nao verificado]
| 82 | 11/2026 | `horas_extras` | 8,18 h | 15,29 h | +7,11 h | C | Em 20/11, o par fechou às 15:30. A p2 atribui 426,55 min à dobra da folga promovida, que o fechamento soma ao total de extras. [dono_frota3/r.md:8] [saida_p2.txt:1, citado na p2] [app/ponto/services/fechamento.py:1121–1128] | não* |
| 82 | 11/2026 | `horas_extras_100` | 6,96 h | 14,07 h | +7,11 h | C | A mesma dobra da folga promovida entra no total de extras a 100%. [dono_frota3/r.md:8] [saida_p2.txt:1, citado na p2] [app/ponto/services/fechamento.py:1121–1127] | não* |
| 82 | 11/2026 | `horas_extras_100_feriado` | 6,96 h | 14,07 h | +7,11 h | C | A mesma dobra entra na rubrica de feriado a 100%. [dono_frota3/r.md:8] [saida_p2.txt:1, citado na p2] [app/ponto/services/fechamento.py:1121–1126] | não* |
| 82 | 11/2026 | `inconsistencias` | 3 | 2 | −1 | B | A saída de 20/11 às 15:30 fechou a entrada das 06:57, eliminando a anomalia de entrada sem saída. [dono_frota3/r.md:9] [saida_p2.txt:1, citado na p2] [app/ponto/adaptador_motor.py:37–43] | não* |
| 114 | 11/2026 | `inconsistencias` | 8 | 7 | −1 | B | Em 21/11, a batida das 19:09 fechou a entrada das 09:58. A anomalia desapareceu no pareamento, e o par ficou fora do recorte. [dono_frota3/r.md:10] [saida_p2.txt:2, citado na p2] [app/ponto/motor_calculo_v2.py:2526–2533,2651–2654] | não* |
| 215 | 11/2026 | `horas_saida_antecipada` | 0 h | 1,05 h | +1,05 h | C | O par normal de 20/11 fechou às 18:01, com marco às 20:00. O teto reduziu a antecipada de 118,83 para 63,29 min, gravados como 1,05 h. [dono_frota3/r.md:11] [saida_p2.txt:3, citado na p2] [app/ponto/motor_calculo_v2.py:352–361,1289–1314] [app/ponto/services/fechamento.py:1162] | não* |
| 215 | 11/2026 | `inconsistencias` | 3 | 2 | −1 | B | A saída de 20/11 às 18:01 fechou a entrada das 11:04, eliminando a anomalia de entrada sem saída. [dono_frota3/r.md:12] [saida_p2.txt:3, citado na p2] [app/ponto/adaptador_motor.py:37–43] | não* |
| 215 | 11/2026 | `turnos_abertos` | 3 | 2 | −1 | C | O mesmo par normal de 20/11 passou de aberto a fechado dentro da competência e saiu do contador. [dono_frota3/r.md:13] [saida_p2.txt:3, citado na p2] [app/ponto/motor_calculo_v2.py:374–375] | não* | [nao verificado]
| 278 | 11/2026 | `inconsistencias` | 1 | 0 | −1 | B | Em 21/11, a batida das 15:45 fechou a entrada das 08:03. A anomalia desapareceu no pareamento, e o par ficou fora do recorte. [dono_frota3/r.md:14] [saida_p2.txt:4, citado na p2] [app/ponto/motor_calculo_v2.py:2526–2533,2651–2654] | não* |
| 468 | 11/2026 | `inconsistencias` | 5 | 3 | −2 | B | Em 21/11, as batidas das 17:15 e das 18:00 passaram de duas entradas sem saída a um par fechado, que ficou fora do recorte. [dono_frota3/r.md:15] [saida_p2.txt:7, citado na p2] [app/ponto/motor_calculo_v2.py:2526–2533,2651–2654] | não* |
| 922 | 11/2026 | `horas_reflexo_dsr` | 0 h | 5,4463 h | +5,4463 h | A | O DSR usa o dia publicado na apuração semanal. O par de 26/10 às 07:00 herdou 25/10 nos dois lados. A causa do aumento fica [nao verificado]. [dono_frota3/r.md:16] [saida_p2.txt:8, citado na p2] [app/ponto/motor_calculo_v2.py:2850–2874,3679–3695] | não* | [nao verificado]
| 446 | 12/2026 | `inconsistencias` | 1 | 2 | +1 | B | Com a retirada do filtro, a entrada de 20/11 às 13h chegou ao pareamento sem saída e gerou uma anomalia antes do recorte. A anomalia de 02/12 aparece nos dois lados. [dono_frota3/r.md:17,19] [saida_p3.txt:6, citado na p3] [app/ponto/adaptador_motor.py:37–43] [app/ponto/motor_calculo_v2.py:2526–2533,2651–2654] | não* |

\* **Exportada tocada: não nas seis combinações consultadas.** Para as empresas 2 e 3 em 10, 11 e 12/2026, ambos os lados registram `ExportacaoDominio = 0`, `competencia_entregue = false` e `exportada_tocada = false`. O vínculo de cada ID com essas empresas e o estado por ID ficam [nao verificado]. O K6 verifica a entrega por empresa e competência, exigindo exportação vigente e sem invalidação. [saida_p1.txt:9–14, citado na p1] [saida_p2.txt:9–15, citado na p2] [saida_p3.txt:9–15, citado na p3] [app/folha/export.py:685–699]

**Conferência entre as partes.** Nas chaves em comum, as partes concordam em antes, depois, delta em horas ou ocorrências e classe. Para 82, 114, 215, 278 e 468, a p2 relata os motivos de novembro usados na tabela, enquanto a p3 os deixa [nao verificado] com sua sonda de dezembro. Para 446, a p2 deixa o motivo de dezembro [nao verificado] e a p3 identifica a entrada sem saída. O `dono_frota3` confirma os valores e as classes de todas essas linhas. Os detalhes das ocorrências vêm das respectivas partes. [dono_frota3/r.md:7–19] [p1/r.md:5–7, anexo] [p2/r.md:3–25, anexo] [p3/r.md:3–23, anexo]

**Competência de 297 e 446**

- **297** — A p2 sondou **11/2026**. O `dono_frota3` confirma o delta de DSR em **10/2026**, competência sondada pela p1. A diferença é entre a competência consultada na p2 e a competência do delta. [dono_frota3/r.md:7] [saida_p1.txt:5, citado na p1] [saida_p2.txt:5, citado na p2]
- **446** — A p2 sondou **11/2026**. O `dono_frota3` confirma o delta de inconsistências em **12/2026**, competência em que a p3 encontrou a anomalia da batida de **20/11**. A carga inclui um dia de borda de cada lado, e o motor registra anomalias antes de recortar os períodos pelo dia da jornada. Isso explica como uma batida de novembro entra no contador de dezembro. [dono_frota3/r.md:17,19] [saida_p2.txt:6, citado na p2] [saida_p3.txt:6, citado na p3] [app/ponto/janelas.py:10–17,21–32] [app/ponto/motor_calculo_v2.py:2526–2533,2651–2654] [app/ponto/services/fechamento.py:1260]

**Deltas sem motivo demonstrado para o opus final**

1. **297 · 10/2026 · `horas_reflexo_dsr` · −0,1838 h (A).** Semana e contribuição que produziram a queda [nao verificado]. Os pares e dias publicados descritos pela p1 são iguais nos dois lados. [dono_frota3/r.md:7] [saida_p1.txt:5, citado na p1] [nao verificado]
2. **922 · 11/2026 · `horas_reflexo_dsr` · +5,4463 h (A).** Semana e contribuição que produziram o aumento [nao verificado]. A herança observada para o par de 26/10 é igual nos dois lados. [dono_frota3/r.md:16] [saida_p2.txt:8, citado na p2]

## 03/12 16:38 · sessao ec4e083f8df8 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: A=0 B=0 C=2 | exportada tocada: nao | proximo: sonda por dia

O `nao` vale para o DIFF fornecido. Os dois contadores de exportadas ficaram em zero e os 21 recortes têm `entregue=false`. O estado em produção é [nao verificado]. `diff_frota/comparacao.json:5464–5658`.

Comparei `587a3f6` com `7fdaec9a3`. O anexo mediu `87b4d1f2` como obra. Os dois SHAs da obra têm o mesmo motor, fechamento e exportador nos caminhos citados abaixo. No motor, a mudança funcional é a entrada da pausa pré-assinalada no cálculo de `Motor12x36` e `MotorComercial`. `diff_frota/comparacao.json:5659–5665`, `app/ponto/motor_calculo_v2.py:2028–2080,3011–3041,3488–3515`, `app/ponto/services/fechamento.py:859–861,1069–1074`, `app/folha/export.py:453–456`.

### Classe 1 · HE50 nova — C

`col1023`, empresa 2, 11/2026, teve **+2,33 h na 0150 e na HE50 mensal, −4,72 h trabalhadas, −4,00 h de intra indenizada e −7,05 h de saldo de banco**. Os valores são mensais. `diff_frota/comparacao.json:1228–1243,4418–4457`.

O ramo novo deduz a pausa e deixa a intra indenizada em zero para o período elegível. O cálculo de HE já existente usa `trabalhado − limite`, e o limite soma ao previsto o menor valor entre o suprimido indenizado e o intervalo já retirado do previsto. Assim, o excedente bruto pode subir se esse complemento do limite cair mais que o trabalhado **no mesmo dia**. O `Motor12x36` calcula por período. O `MotorComercial` zera a HE por período e refaz a conta por dia no fechamento. A tolerância e a faixa de HE50 são aplicadas nessas contas. O fechamento soma a HE50 e o exportador a leva ao evento da 0150. `app/ponto/motor_calculo_v2.py:1980–1998,3011–3041,3093–3112,3488–3515,3578–3596,3639–3678`, `app/ponto/services/fechamento.py:1069–1074`, `app/folha/export.py:453–456`.

A L-031 e o aval V2 mandam deduzir a pausa cadastrada elegível sem gerar HE pela pausa. Falta ver, **por dia**, qual motor e limite foram usados, quanto a pausa reduziu o trabalhado e o limite, e em que trecho ficaram os minutos novos de HE50 após a janela L-097 e a decisão de HE. Se a divergência nascer no complemento do limite, o ponto a julgar é `BUG-HE-INTRA-DOBRADA`. Se nascer na aceitação de uma ponta, o juiz é `JANELA-DE-HE` (L-097). O ramo que explica os **+2,33 h** e o dono pela L-099 seguem [nao verificado]. `app/docs/LEIS.md:79–80,115,122,410`, `app/docs/BACKLOG.md:2763`, `app/docs/PROMPTS.md:2901`, `app/ponto/motor_calculo_v2.py:1924–1935,1960–1998`.

### Classe 2 · Resíduo de trabalhadas e banco — C

São **28 pares** com queda de trabalhadas sem delta mensal de intra, **15** com quedas de magnitudes diferentes, **2** só com queda de intra e **1** só com queda de banco (`col826`, 10/2026, **−0,01 h**). Em `col504`, trabalhadas e banco caem **20 h, 16 h e 5 h**, respectivamente em 10, 11 e 12/2026. O par de `col1023` também entra no grupo de magnitudes diferentes. `diff_frota/comparacao.json:1773,2266,3474,4418–4457,4842`.

O ramo novo exige um único turno fechado, duas batidas de borda, dia de trabalho e vínculo com `intervalo_indenizavel=False`. A pausa fixa é recortada à janela efetiva, que pode devolver zero minuto. A pausa livre deduz a duração cadastrada limitada ao tamanho do par. O comercial entra nesse ramo acima de **240 min**, enquanto a indenização no caminho anterior exige mais de **360 min** após a pausa batida. Isso permite cair trabalhadas com intra já zerada, cair só intra quando o recorte da pausa é zero, ou as duas caírem em magnitudes diferentes. No comercial, o banco soma por semana **trabalhado − extras pagos − jornada proporcional**, com tratamento próprio para a dobra e arredondamento ao fim da fatia. `app/ponto/motor_calculo_v2.py:2000–2080,2130–2138,3011–3041,3488–3515,3680–3712`, `app/ponto/services/fechamento.py:344–360,1225`.

Esses caminhos são compatíveis com o aval V2, que manda descontar o cadastrado e preservar o cálculo da pausa batida curta. Falta provar **por dia** o ramo escolhido, a pausa cadastrada e a efetivamente deduzida, o suprimido anterior e os componentes do banco antes do arredondamento. Isso vale também para os **−41 h de `col504`** e para o banco isolado. A atribuição de cada diferença à obra, a outro juiz, ao cadastro ou à batida segue [nao verificado]. A competência 10 integra a investigação como Pauta DP, conforme o aval. `app/docs/BACKLOG.md:2763`, `app/docs/LEIS.md:79–80,122`, `app/ponto/management/commands/e6_oraculo.py:98–110,182–195`.

### Sonda por dia · roteiro para execução futura

O molde `logs/RAMO2-HERANCA-VAO/sombra_dono4/lanca.sh` na cópia está [nao verificado]. O roteiro usa o `diff_frota/lanca.sh` fornecido e a entrada de leitura do fechamento. `diff_frota/lanca.sh:33–65`, `app/ponto/services/fechamento.py:528–553`.

1. **Recorte.** Ler `mensal.deltas`, agrupar por empresa, ID de colaborador e competência e calcular os deltas com `Decimal`. Selecionar os quatro grupos da classe 2 pelos campos trabalhadas, intra e saldo. Incluir `col1023` na 11/2026 e deduplicar o par. Rodar a **competência inteira**, com o corte da empresa e as batidas da véspera e do dia seguinte. `diff_frota/comparacao.json:1773,4418–4457`, `app/ponto/services/fechamento.py:725–738`.
2. **Coletor.** Chamar `recalcular_fechamento_mes(..., colaborador_ids=ids, somente_leitura=True, retornar_objeto=True, lavrar_dias_pagos=False, propagar_falha=True)`. Instrumentar em memória a apuração por fatia e os ramos citados. Imprimir JSONL por `colab_id`, competência e `data_turno`, com **previsto, trabalhado, pausa deduzida, intra indenizada, HE50, HE100 e contribuição ao banco**, em minutos com a precisão do cálculo. Juntar motor, flag do vínculo, marcos, pausa declarada e recortada, limite de HE antes e depois do complemento, decisão de HE e batidas com tipo e `timezone.localtime(b.timestamp).isoformat()`. Para o banco, imprimir também os componentes por semana e fatia, preservando o agrupamento por dia que cada parcela realmente usa. A saída usa uma lista explícita de campos e o script propaga falhas sem `try/except`. `app/ponto/services/fechamento.py:325–374,528–553,859–861`, `app/ponto/motor_calculo_v2.py:2030–2079,3583–3588,3694–3712`, `app/ponto/management/commands/e6_oraculo.py:149–154`.
3. **Lançador.** Conferir as duas árvores com `git --no-optional-locks -C "$arvore" rev-parse HEAD` e `git --no-optional-locks -C "$arvore" status --porcelain=v1 --untracked-files=all`. Usar a base `7fdaec9a3` e o SHA pedido `587a3f6`. Sob a mesma trava, `exec 8<"$raiz/logs/sombra.lock"` e `flock -x -w 7200 8`, fazer `bash bin/sombra.sh --conferir` e conferir `sha256sum .sombra_stamp` antes, entre e depois das rodadas. Para cada árvore, usar o `docker run` do anexo com `--read-only`, mounts `readonly`, `config.settings.sombra`, `POSTGRES_HOST=sombra_db` e `PGOPTIONS='-c default_transaction_read_only=on'`. O comando do coletor é `python -B /sombra/sonda_dia.py "$sha" "$stamp_sha" "$instante"`, no schema `juliani`, com o mesmo instante nas duas rodadas. Se o carimbo disponível diferir do anexo, identificar a rodada como nova medição. `diff_frota/lanca.sh:7–12,33–87`, `diff_frota/comparacao.json:5659–5665`, `bin/sombra.sh:410–429`, `app/config/settings/sombra.py:29,47–51`.
4. **Conferência e dono.** Comparar antes × obra pela chave diária e reconciliar as somas com o fechamento em memória, incluindo os arredondamentos da fatia e do mensal. Na classe 1, localizar os minutos que entraram na HE50. Na classe 2, fechar trabalhadas e intra por dia e banco por semana e fatia. Para a divergência que sobrar após conferir o contrato, passar os insumos do dia a `InsumosDoDono.dono(data)`. A L-099 encaminha CADASTRO e BATIDA ao admin e dá à ESTRUTURA o ramo que divergiu. A reconciliação e os donos efetivos seguem [nao verificado]. `app/ponto/motor_calculo_v2.py:3663–3712`, `app/ponto/services/fechamento.py:1069–1074,1100–1105,1125,1225`, `app/ponto/management/commands/e6_oraculo.py:98–110,182–195`, `app/docs/LEIS.md:122`.

## 03/12 16:36 · sessao b9b26622fddc · E4C-F5-82-FALTA · leitura · origem=Code

RESUMO: 5 classes | da obra: 3 | ambiente/pre-existente: 2 | proximo: c22 construtor

1. **`SeloEscritorUnicoTest` — da obra, 9 subtests.** A inclusão de `_CARTAO_NAO_INFORMADO` deslocou os nove sítios em uma linha. Como `CORPO` usa a linha na identidade de cada chamada, o censo reporta os mesmos escritores como novos. O teste passou na base `dc4b9867d3`. **Cura mínima:** atualizar as nove linhas de `CORPO` em `app/chamados/tests/e4b_c12_ast.py:18`. `app/chamados/models.py:26`, `app/chamados/models.py:212`, `app/chamados/tests/e4b_c12_ast.py:221`, `app/chamados/tests/test_e4b_c12_selo.py:32`.

2. **`BaseDaIdentidadeATodoSitioTest` — da obra, mesma causa.** A asserção sobre os sítios conhecidos passou. A seguinte recebeu os nove escritores em `outros`. O teste passou na base `dc4b9867d3`. **Cura mínima:** o mesmo ajuste em `CORPO`. Com as nove linhas corrigidas em memória, o verificador encontrou 55 sítios na porta e zero escritores adicionais. `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54`, `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:57`, `app/chamados/tests/e4b_c12_verificar.py:138`, `app/chamados/tests/e4b_c12_ast.py:18`.

3. **`CatracaTurnoDoParTest` — da obra.** O `import re` deslocou a ocorrência B1 de `api_bater_ponto` da linha 719 para a 721. Foi a única divergência entre o censo e `LINHAS_REGISTRADAS` no SHA. Na base `dc4b9867d3`, o censo bateu com o registro. **Cura mínima:** trocar `[719]` por `[721]` nessa entrada de `app/core/tests/test_medida_turno_do_par.py:262`. `app/api/views.py:1`, `app/api/views.py:721`, `app/core/tests/test_medida_turno_do_par.py:565`.

4. **`SmokeCliqueAusenciaEfeitoTest` — ambiente/pre-existente.** O runner devolveu `Invalid InterceptionId.` enquanto aguardava o GET após o clique. A falha ocorreu na checagem de `motivo`, antes das asserções de efeito, chips e painel. O teste e o runner são idênticos aos da base. Qual requisição perdeu o ID e por quê [nao verificado]. **Cura mínima proposta:** relançar o smoke. Se repetir, identificar a requisição no tratamento de `Fetch.requestPaused` e tolerar apenas o cancelamento confirmado de recurso secundário, preservando a checagem do GET principal. `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:176`, `app/core/tests/smoke_feriado_chromium.js:58`.

5. **`SmokeCliqueFeriadoViraTrabalhoTest` — ambiente/pre-existente.** O Node saiu com código 1 após `Chromium encerrou (0)`, antes da checagem do mutante. Nesse cenário, o runner recebe respostas HTMX sem `urlRecarga`. Por esse caminho, a promessa de interceptação fica sem `catch` e o `finally` chama `kill()` com `encerrando` falso. O teste e o runner são idênticos aos da base. O gatilho exato da saída [nao verificado]. **Cura mínima proposta:** tratar as promessas de interceptação também nesse caminho e marcar o encerramento antes do `kill()`, distinguindo a limpeza esperada de uma saída prematura. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764`, `app/core/tests/smoke_feriado_chromium.js:41`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/smoke_feriado_chromium.js:131`.

A reprodução na main `df390502d` fica **[nao verificado]** para as cinco classes.

## 03/12 16:33 · sessao 4084cfc8a266 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO: causa=a [nao verificado] | A sonda encontrou um par diferente do `(5, 5)` fixado pelo DIFF22 para a empresa 2 em 10/2026 (`compara_dia.py:10–17,52–55`, `sonda.err:1`) | proximo: medir o par no `obra_saida` da sombra atual (`lanca_sombra.sh:82–88`).

1. **De onde vieram as contagens?** O comentário de `CONTAGENS_DIFF22` aponta para `anexo_tri.md` e para os registros de `sombra.out:2–4,8–9,12–14,18–19`. O par registrado para empresa 2 em 10/2026 é `(5, 5)`. O identificador exato do DIFF, a base restaurada e a hora da medição estão [nao verificado]. (`compara_dia.py:10–17`)

   Nesta rodada, o cartório veio de `abono_dia1_obra.py`, com a árvore em `a558b47409f02b04fca7c3d0719c6e77584ac018`, no banco `sombra`, schema `juliani`, host `sombra_db`. O lançador usa a sombra já disponível, exige carimbo do dia com status `OK` e confere se os hashes do carimbo e da lavra se mantêm entre as duas coletas. A data e a hora do `--refazer`, os dumps restaurados e o uso de `--dump-agora` nesta rodada estão [nao verificado]. Para identificar a restauração, faltam `SOMBRA_REFEITA`, `SOMBRA_DUMP` e a linha que lista os nomes dos dumps. (`lanca_sombra.sh:11–18,25–35,53–54,62–88`, `app/config/settings/sombra.py:29,47–51`, `bin/sombra.sh:236–253,302–305`)

2. **Por que (a) fica como hipótese?** O relato do hash `09_10` da empresa 2 em 10/2026 e dos cinco casos fora aponta para o mesmo lote [nao verificado]. Para ligar essa mudança à falha, faltam os carimbos das duas medições e os pares `(id, dia)` do cartório histórico e do atual. A guarda confirma apenas que o tamanho dos conjuntos divergiu. Para testar **(b)**, compare o JSON bruto com os conjuntos deduplicados pelo comparador. Para testar **(c)**, compare o recorte do produtor com o do DIFF22 sobre a mesma base. As duas verificações dependem do JSON atual e do produtor ou registro histórico correspondente [nao verificado]. (`compara_dia.py:37–55`, `sonda.err:1`)

3. **Como medir?** Com `obra_saida` em memória, após a conferência de `lanca_sombra.sh:84`, rode o comando abaixo. Ele imprime só empresa, competência e o par de contagens, com a mesma deduplicação da guarda. A medição na sombra atual está [nao verificado]. (`lanca_sombra.sh:82–88`, `compara_dia.py:39–45,52–55`)

   ```bash
   printf '%s\n' "$obra_saida" | python3 -B -c '
   import json
   import sys

   linhas = [s.removeprefix("ABONO_DIA ") for s in sys.stdin if s.startswith("ABONO_DIA ")]
   if len(linhas) != 1:
       sys.exit("dump obra ausente ou duplicado [nao verificado]")
   dump = json.loads(linhas[0])
   if (dump["fase"], dump["banco"], dump["schema"]) != ("obra", "sombra", "juliani"):
       sys.exit("origem divergente [nao verificado]")
   for lote in dump["cartorio"]:
       candidatos = len(set(map(tuple, lote["candidatos"])))
       relavrados = len(set(map(tuple, lote["relavrados"])))
       print(lote["empresa"], lote["competencia"], (candidatos, relavrados))
   '
   ```

## 03/12 16:27 · sessao 6162396f2dcc · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: 197 mudancas | exportada tocada: nao | sem dono: 2 | proximo: PARADA do apply por HE50 e residuo mensal

As **197 mudanças de rubrica** atingem **153 pares colaborador–competência**, com **99 colaboradores distintos**. O mensal tem **461 mudanças de campo** em **177 pares**, com **113 colaboradores distintos**. Todos os pares com rubrica alterada também aparecem no mensal. **Colaborador–dia, inclusive por rubrica [nao verificado]**. O anexo traz valores por competência e não traz datas de turno. A unidade de “sem dono” no resumo é **classe de mudança**. `diff_frota/comparacao.json:63`, `:1773`, `:5467`.

**Exportada tocada: 0.** Os dois contadores, rubricas e mensal, são zero. Os 21 recortes empresa–competência estão marcados `entregue=false`. O estado das exportadas em produção [nao verificado]. `diff_frota/comparacao.json:5464–5658`.

### Impacto por rubrica

Cada célula mostra **pares colaborador–competência · delta em horas e minutos (horas decimais)**. Os minutos foram arredondados depois da soma. As duas contagens da última coluna são deduplicadas dentro de cada recorte. `diff_frota/comparacao.json:20`, `:63`, `:5467`.

| Competência | Empresa | 0243 · intrajornada | 8069 · faltas parciais | 0150 · HE50 | Pares rubrica / mensal |
|---|---:|---:|---:|---:|---:|
| 10/2026 | 1 | 1 · −2h00 (−2,00) | — | — | 1 / 1 |
| 10/2026 | 2 | 39 · −219h00 (−219,00) | 18 · +21h47 (+21,78) | — | 41 / 47 |
| 10/2026 | 3 | 9 · −48h30 (−48,50) | 1 · +0h16 (+0,27) | — | 9 / 11 |
| 10/2026 | 4 | 3 · −12h00 (−12,00) | — | — | 3 / 3 |
| **10/2026** | **Total** | **52 · −281h30 (−281,50)** | **19 · +22h03 (+22,05)** | — | **54 / 62** |
| 11/2026 | 1 | 1 · −13h00 (−13,00) | — | — | 1 / 1 |
| 11/2026 | 2 | 46 · −244h12 (−244,20) | 18 · +15h42 (+15,70) | 1 · +2h20 (+2,33) | 49 / 54 |
| 11/2026 | 3 | 8 · −49h20 (−49,33) | 2 · +2h28 (+2,47) | — | 9 / 10 |
| 11/2026 | 4 | 1 · −1h12 (−1,20) | 1 · +1h12 (+1,20) | — | 1 / 1 |
| **11/2026** | **Total** | **56 · −307h44 (−307,73)** | **21 · +19h22 (+19,37)** | **1 · +2h20 (+2,33)** | **60 / 66** |
| 12/2026 | 1 | 1 · −1h00 (−1,00) | 1 · +0h59 (+0,99) | — | 1 / 1 |
| 12/2026 | 2 | 28 · −92h00 (−92,00) | 10 · +5h11 (+5,18) | — | 30 / 39 |
| 12/2026 | 3 | 6 · −19h30 (−19,50) | — | — | 6 / 7 |
| 12/2026 | 4 | 2 · −3h00 (−3,00) | — | — | 2 / 2 |
| **12/2026** | **Total** | **37 · −115h30 (−115,50)** | **11 · +6h10 (+6,17)** | — | **39 / 49** |
| **Frota** | | **145 · −704h44 (−704,73)** | **51 · +47h35 (+47,59)** | **1 · +2h20 (+2,33)** | **153 / 177** |

As empresas 20, 21 e 29 têm zero pares e delta zero nas três competências. Os 145, 51 e 1 pares da frota correspondem a 93, 35 e 1 colaboradores distintos, respectivamente. `diff_frota/comparacao.json:4–18`, `:5467–5658`.

| Campo mensal | Pares | Delta |
|---|---:|---:|
| Intrajornada indenizada | 148 | −709h44 (−709,73 h) |
| Horas trabalhadas | 174 | −763h50 (−763,84 h) |
| Saldo de banco de horas | 70 | −172h30 (−172,50 h) |
| Atraso | 42 | +29h52 (+29,86 h) |
| Saída antecipada | 25 | +18h22 (+18,36 h) |
| Horas extras totais / HE50 | 1 em cada campo, mesmo par | +2h20 (+2,33 h) em cada campo |

Fonte dos campos mensais: `diff_frota/comparacao.json:1643–1772`.

### Regra, dono e alcance

- **0243 e redução da jornada líquida.** A L-031 explica a classe. Em dia de trabalho com turno fechado, duas batidas de borda e pausa cadastrada, `intervalo_indenizavel=False` deduz a pausa e zera a indenização daquele período. O intervalo indenizável ou batido curto segue o cálculo do suprimido. Menos horas líquidas também podem reduzir o banco. A elegibilidade de cada dia [nao verificado]. No cruzamento, os 148 pares com queda de intra no mensal incluem os 145 da 0243 e três pares de `col868`. O motivo da diferença de cobertura [nao verificado]. `app/docs/LEIS.md:79–80`, `app/docs/BACKLOG.md:2767`, `app/ponto/motor_calculo_v2.py:2028–2080`, `:3011–3041`, `:3491–3515`, `:3680–3712`, `diff_frota/comparacao.json:63`, `:1773`.
- **8069.** É um efeito indireto compatível com a L-093. Menos tempo trabalhado eleva o teto `previsto − trabalhado`, o que pode aumentar o desconto de pontualidade que já existia antes do teto. Nos **51 pares**, o aumento da rubrica bate com a soma dos deltas de atraso e saída antecipada e cabe na redução mensal de trabalhadas. O teto aplicado em cada dia [nao verificado]. `app/docs/LEIS.md:111`, `app/ponto/motor_calculo_v2.py:1113–1138`, `app/folha/export.py:400–416`, `diff_frota/comparacao.json:63`, `:1773`.
- **SEM DONO 1 — HE50 nova.** `col1023`, empresa 2, 11/2026, ganha **+2h20 (+2,33 h)** na 0150 e perde **−4h43 (−4,72 h)** de trabalhadas. A pausa pré-assinalada em si não gera HE pela L-031. O motor também recalcula o limite de HE quando cai o suprimido indenizado. O dia e a origem do excedente [nao verificado]. Abrir pela L-099 com o cálculo de HE por dia e os limites antes/depois. `diff_frota/comparacao.json:1228`, `:4426`, `:4442`, `app/docs/LEIS.md:79`, `:122`, `app/ponto/motor_calculo_v2.py:1960–1998`, `:3093–3112`.
- **SEM DONO 2 — resíduo de trabalhadas e banco.** **28 pares** perdem **−56h41 (−56,69 h)** de trabalhadas sem delta de intra no mensal. `col504` concentra **−41h00 (−41,00 h)** em três competências, também refletidas no banco. Há ainda **15 pares** em que as duas quedas têm magnitudes diferentes, **2** em que só a intra cai e **1** com banco isolado. O contrato usa a duração cadastrada para deduzir a pausa e o mínimo para calcular o suprimido, então a igualdade dos deltas mensais não é exigida. Atribuir o resíduo por dia a **ESTRUTURA, CADASTRO ou BATIDA** requer os insumos diários da L-099 [nao verificado]. `diff_frota/comparacao.json:1773`, `:2266`, `:3474`, `:4842`, `app/ponto/motor_calculo_v2.py:2000–2026`, `:2062–2079`, `app/ponto/management/commands/e6_oraculo.py:53–70`, `:98–110`.

**Batida fabricada e efeito fora da pausa.** O ramo lido exige as duas batidas reais nas bordas do turno, recorta a pausa cadastrada à janela efetiva e grava o desconto no objeto de cálculo. A pausa livre lança minutos sem criar uma janela. A criação, alteração ou reatribuição de batidas na frota [nao verificado]. A 8069 mostra efeito financeiro nas pontas do turno, compatível com o teto da L-093. A HE50 nova e o resíduo mensal são os sinais pendentes. Alteração efetiva de minutos fora da pausa [nao verificado]. `app/ponto/motor_calculo_v2.py:2028–2091`, `:2130–2138`, `:2511–2518`, `diff_frota/comparacao.json:14–18`, `:1228`, `:1773`.

**Próximo passo.** Manter o apply parado enquanto se apuram as duas classes, depois preparar a reversão com SHA antes do apply autorizado. Outubro integra a medição, e o contrato V2 registra 09/10 só para Pauta DP. O `stamp_sha256` identifica o carimbo informado no anexo. Snapshot de reversão e carimbo conferido de forma independente [nao verificado]. `app/docs/BACKLOG.md:1962`, `:2767`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–24`, `diff_frota/comparacao.json:5659–5665`.

## 03/12 16:27 · sessao 1b05f4df9e83 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: parte 2 | 8 ids 13 linhas com delta | exportada tocada: nao | proximo: juntar as 3 partes

Os 13 deltas vêm do diff reproduzido em `r.md`, com as classes A/B/C preservadas. A sonda detalha 11 desses deltas nas competências correspondentes. Para 297 e 446, ela traz 11/2026, enquanto os deltas do diff são de 10/2026 e 12/2026, respectivamente. [r.md:3–17, anexo] [saida_p2.txt:1–8,15, anexo]

**Exportação.** Nas seis combinações consultadas, empresas 2 e 3 × competências 10, 11 e 12/2026, `ExportacaoDominio = 0`, `competencia_entregue = false` e `exportada_tocada = false` antes e depois. Nenhuma combinação consultada acionou os três indicadores. A coluna **Exportada** reflete esse recorte. O vínculo de cada ID com a empresa está [nao verificado]. [saida_p2.txt:1–15, anexo] [app/folha/export.py:685–699]

Na cópia, o item (c) está em [CORTES.md:654](/home/ronald/codex_ws/848b71c763f557cdb0b2801b80a3b81ca4c46556/app/docs/CORTES.md:654). A remoção do filtro entrega as batidas da borda ao motor. As anomalias são registradas no pareamento, antes do recorte pelo dia da jornada. [app/ponto/services/fechamento.py:389–399,1260–1266] [app/ponto/motor_calculo_v2.py:2522–2533,2651–2654]

| ID colab | Competência | Empresa | Rubrica | Antes | Depois | Delta | Classe | Motivo pela regra | Exportada |
|---:|:---:|---|---|---:|---:|---|:---:|---|---|
| 297 | 10/2026 | [nao verificado] | `horas_reflexo_dsr` | 0,8367 h | 0,6529 h | ≈ −0 h 11 min (−0,1838 h) | A | A semana das extras e o divisor usam o dia publicado da jornada. Semana e contribuição exata em outubro [nao verificado]. [r.md:7, anexo] [saida_p2.txt:5, anexo] [app/ponto/motor_calculo_v2.py:2850–2874] | Não no recorte | [nao verificado]
| 82 | 11/2026 | [nao verificado] | `horas_extras` | 8,18 h | 15,29 h | ≈ +7 h 07 min (+7,11 h) | C | Com a borda no pareamento, o turno de 20/11 fechou às 15:30 no próprio dia. A folga promovida gerou 426,55 min de dobra, somados ao total. [r.md:8, anexo] [saida_p2.txt:1, anexo] [app/ponto/services/fechamento.py:1121–1128] | Não no recorte |
| 82 | 11/2026 | [nao verificado] | `horas_extras_100` | 6,96 h | 14,07 h | ≈ +7 h 07 min (+7,11 h) | C | A dobra da folga promovida de 20/11 também entra nas extras de 100%. [r.md:8, anexo] [saida_p2.txt:1, anexo] [app/ponto/services/fechamento.py:1121–1127] | Não no recorte |
| 82 | 11/2026 | [nao verificado] | `horas_extras_100_feriado` | 6,96 h | 14,07 h | ≈ +7 h 07 min (+7,11 h) | C | A mesma dobra entra na rubrica de 100% de feriado. [r.md:8, anexo] [saida_p2.txt:1, anexo] [app/ponto/services/fechamento.py:1121–1126] | Não no recorte |
| 82 | 11/2026 | [nao verificado] | `inconsistencias` | 3 | 2 | −1 ocorrência | B | A saída de 20/11 às 15:30 fechou a entrada das 06:57 e eliminou a anomalia de entrada sem saída. [r.md:9, anexo] [saida_p2.txt:1, anexo] | Não no recorte |
| 114 | 11/2026 | [nao verificado] | `inconsistencias` | 8 | 7 | −1 ocorrência | B | Em 21/11, a batida das 19:09 passou a fechar o par iniciado às 09:58. O par foi recortado e a anomalia de entrada sem saída desapareceu. [r.md:10, anexo] [saida_p2.txt:2, anexo] | Não no recorte | [nao verificado]
| 215 | 11/2026 | [nao verificado] | `horas_saida_antecipada` | 0 h | 1,05 h | +1 h 03 min (+1,05 h) | C | O par normal de 20/11 fechou às 18:01, com marco às 20:00. O teto reduziu a antecipada de 118,83 para 63,29 min, gravados como 1,05 h. [r.md:11, anexo] [saida_p2.txt:3, anexo] [app/ponto/services/fechamento.py:1162] | Não no recorte |
| 215 | 11/2026 | [nao verificado] | `inconsistencias` | 3 | 2 | −1 ocorrência | B | A saída das 18:01 fechou a entrada de 20/11 às 11:04 e eliminou a anomalia. [r.md:12, anexo] [saida_p2.txt:3, anexo] | Não no recorte |
| 215 | 11/2026 | [nao verificado] | `turnos_abertos` | 3 | 2 | −1 turno | C | O mesmo par normal de 20/11 passou de aberto a fechado dentro da competência. [r.md:13, anexo] [saida_p2.txt:3, anexo] [app/ponto/motor_calculo_v2.py:374–375] | Não no recorte | [nao verificado]
| 278 | 11/2026 | [nao verificado] | `inconsistencias` | 1 | 0 | −1 ocorrência | B | Em 21/11, a batida das 15:45 passou a fechar o par iniciado às 08:03. O par foi recortado e a anomalia desapareceu. [r.md:14, anexo] [saida_p2.txt:4, anexo] | Não no recorte | [nao verificado]
| 468 | 11/2026 | [nao verificado] | `inconsistencias` | 5 | 3 | −2 ocorrências | B | Em 21/11, as batidas das 17:15 e das 18:00 passaram de duas entradas sem saída a um par fechado, recortado da competência. [r.md:15, anexo] [saida_p2.txt:7, anexo] | Não no recorte |
| 922 | 11/2026 | [nao verificado] | `horas_reflexo_dsr` | 0 h | 5,4463 h | ≈ +5 h 27 min (+5,4463 h) | A | A apuração semanal lê o dia publicado. A sonda mostra o par de 26/10 às 07:00 herdando 25/10 dos dois lados, com vão de cerca de 3 h 40 min. A contribuição exata por semana está [nao verificado]. [r.md:16, anexo] [saida_p2.txt:8, anexo] [app/ponto/motor_calculo_v2.py:2590–2629,2850–2874] | Não no recorte | [nao verificado]
| 446 | 12/2026 | [nao verificado] | `inconsistencias` | 1 | 2 | +1 ocorrência | B | O diff registra uma anomalia líquida a mais, classificada como pareamento de borda. Dia e motivo em dezembro [nao verificado]. [r.md:17,19, anexo] [saida_p2.txt:6, anexo] | Não no recorte |

## 03/12 16:26 · sessao 5b4ba9f9927e · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: parte 3 | 8 ids 13 linhas com delta | exportada tocada: nao | proximo: juntar as 3 partes

Os valores e as classes vêm de `dono_frota3/r.md:7–17`. A sonda detalha o pareamento dos oito IDs em **12/2026**. Os motivos específicos dos deltas de **10/2026** e **11/2026** que a sonda não mostra estão marcados abaixo. [saida_p3.txt:1–8,15]

O item (c) está em `app/docs/CORTES.md:654` nesta cópia. A remoção do filtro deixa as batidas da borda chegarem ao motor. O motor registra as anomalias no pareamento, antes de aplicar a herança e recortar os períodos pelo dia da jornada. [app/ponto/services/fechamento.py:389–399,1260–1266] [app/ponto/motor_calculo_v2.py:2526–2533,2590–2629,2651–2654]

| ID colab | Competência | Empresa | Rubrica | Antes | Depois | Delta | Classe | Motivo pela regra | Exportada |
|---:|:---:|:---|---|---:|---:|---|:---:|---|:---:|
| 297 | 10/2026 | [nao verificado] | `horas_reflexo_dsr` | 0,8367 h | 0,6529 h | −0 h 11,028 min (−0,1838 h) | A | A herança usa o dia publicado da jornada para atribuir as extras à semana e contar os dias trabalhados no divisor. Semana e pares do delta [nao verificado]. [dono_frota3/r.md:7] [app/ponto/motor_calculo_v2.py:2850–2874,3679–3695] | não* | [nao verificado]
| 82 | 11/2026 | [nao verificado] | `horas_extras` | 8,18 h | 15,29 h | +7 h 6,6 min (+7,11 h) | C | O acréscimo coincide com o das duas rubricas de 100%, como na propagação da dobra de feriado ao total. Par, dia publicado e ramo da dobra [nao verificado]. [dono_frota3/r.md:8] [app/ponto/services/fechamento.py:1109–1128] | não* | [nao verificado]
| 82 | 11/2026 | [nao verificado] | `horas_extras_100` | 6,96 h | 14,07 h | +7 h 6,6 min (+7,11 h) | C | A dobra de feriado pode entrar nos 100% pelo período normal ou pela promoção da folga trabalhada. Origem do delta e vínculo com a remoção do filtro [nao verificado]. [dono_frota3/r.md:8] [app/ponto/services/fechamento.py:1112–1128] | não* |
| 82 | 11/2026 | [nao verificado] | `horas_extras_100_feriado` | 6,96 h | 14,07 h | +7 h 6,6 min (+7,11 h) | C | O acréscimo é compatível com a dobra de feriado. Par, dia publicado e caminho da dobra após a remoção do filtro [nao verificado]. [dono_frota3/r.md:8] [app/ponto/services/fechamento.py:1113–1128] | não* | [nao verificado]
| 82 | 11/2026 | [nao verificado] | `inconsistencias` | 3 | 2 | −1 ocorrência | B | Pareamento da borda, com uma anomalia líquida a menos. Ocorrência e motivo [nao verificado]. [dono_frota3/r.md:9,19] | não* |
| 114 | 11/2026 | [nao verificado] | `inconsistencias` | 8 | 7 | −1 ocorrência | B | Pareamento da borda, com uma anomalia líquida a menos. Dia e motivo [nao verificado]. [dono_frota3/r.md:10,19] | não* |
| 215 | 11/2026 | [nao verificado] | `horas_saida_antecipada` | 0 h | 1,05 h | +1 h 03 min (+1,05 h) | C | A rubrica soma antecipadas dos períodos normais. Par, marco de saída e valores antes e depois do teto que explicariam o delta [nao verificado]. [dono_frota3/r.md:11] [app/ponto/motor_calculo_v2.py:352–361,1150–1158] | não* |
| 215 | 11/2026 | [nao verificado] | `inconsistencias` | 3 | 2 | −1 ocorrência | B | Pareamento da borda, com uma anomalia líquida a menos. Se foi a mesma ocorrência da queda em `turnos_abertos` [nao verificado]. [dono_frota3/r.md:12,19] | não* |
| 215 | 11/2026 | [nao verificado] | `turnos_abertos` | 3 | 2 | −1 turno | C | O contador soma períodos normais abertos. Se o par ganhou saída, foi recortado ou passou a folga trabalhada [nao verificado]. [dono_frota3/r.md:13] [app/ponto/motor_calculo_v2.py:374–375,2651–2654,2690–2716] | não* | [nao verificado]
| 278 | 11/2026 | [nao verificado] | `inconsistencias` | 1 | 0 | −1 ocorrência | B | Pareamento da borda, com uma anomalia líquida a menos. Dia e motivo [nao verificado]. [dono_frota3/r.md:14,19] | não* |
| 468 | 11/2026 | [nao verificado] | `inconsistencias` | 5 | 3 | −2 ocorrências | B | Pareamento da borda, com duas anomalias líquidas a menos. Dias e motivos [nao verificado]. [dono_frota3/r.md:15,19] | não* |
| 922 | 11/2026 | [nao verificado] | `horas_reflexo_dsr` | 0 h | 5,4463 h | +5 h 26,778 min (+5,4463 h) | A | A herança usa o dia publicado da jornada para atribuir as extras à semana e contar os dias trabalhados no divisor. Semana e par que geraram o valor [nao verificado]. [dono_frota3/r.md:16] [app/ponto/motor_calculo_v2.py:2850–2874,3679–3695] | não* | [nao verificado]
| 446 | 12/2026 | [nao verificado] | `inconsistencias` | 1 | 2 | +1 ocorrência | B | Sem o filtro, as batidas de 20/11 chegaram ao pareamento. A entrada de 13h ficou sem saída e gerou uma anomalia antes do recorte. A anomalia de 02/12 aparece nos dois lados. [dono_frota3/r.md:17] [saida_p3.txt:6] [app/ponto/adaptador_motor.py:37–43] | não* |

\* **Exportação nas combinações fornecidas.** Para as empresas **2 e 3**, em **10, 11 e 12/2026**, os dois lados têm `ExportacaoDominio = 0`, `competencia_entregue = false` e `exportada_tocada = false`. Nenhuma das seis combinações medidas aciona qualquer dos três critérios. O vínculo de cada ID com a respectiva empresa está [nao verificado]. [saida_p3.txt:1–15]

_9995 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
