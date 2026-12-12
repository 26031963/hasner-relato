# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 13:13** · publicado em **12/12/2026 13:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 13:13 · sessao cd82a8e024aa · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado 1 | proximo: tratar o desconto duplicado do previsto em obra própria | onde: app/ponto/motor_calculo_v2.py:3275

**DECIDIDO PELA LEI L-085 + CLT art. 59 + Lei 605/49 e Súmula 172:** no recorte do teste, são **360 min de HE** (`240 + 240 − 120`) e **6 h de reflexo no DSR** (`6 h ÷ 1 dia trabalhado × 1 repouso`). O previsto se consome **uma vez por jornada**. A L-085 atribui a madrugada ao dia de início, inclusive para o DSR. A regra de excesso compara o total com o previsto do dia. Pelo critério cronológico do corte `V3-HE-ANCORA`, os primeiros 120 min do primeiro par cumprem o previsto. Sobram **120 min de HE no primeiro par e 240 min no último**. [LEIS.md:117](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/LEIS.md:117) · [periodo.py:126](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/calculador/periodo.py:126) · [RELATO-ARQUIVO.md:48142](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/RELATO-ARQUIVO.md:48142) · [motor_calculo_v2.py:3053](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3053)

O corte `RAMO2-LEI-A-0303-0755` confirma a unidade no caso de feriado com dois pares e vão inferior a 6 h. O `RAMO2 (b)` mantém a cauda no trabalhado e deixa sua classificação como HE sujeita à janela da L-097. Os **360 min e 6 h** valem para a base integral do caso apresentado. Autorização, habitualidade e valor efetivamente pago em produção ficam **[nao verificado]**. A L-094 trata das condições para mudança de dinheiro em deploy. [CORTES.md:658](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/CORTES.md:658) · [PROMPTS.md:2846](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:2846) · [LEIS.md:112](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/LEIS.md:112)

**De onde vieram as 2 h.** Na main `6d4b3f393`, o mock respondia pelo instante da entrada: **240 min no primeiro par e 120 min na cauda**. O motor da época chamava `_jornada_do_dia(e)` dentro de cada par. Daí `(240 − 240) + (240 − 120) = 120 min`, que davam **2 h de reflexo**. O teste media se o DSR usava o dia herdado para somar as extras e contar os dias trabalhados, com a HE produzida pelo motor da época. A trilha aponta para o corte `HERANCA-CLASSE-LE-O-JUIZ-2911-2320`, na c11 `ae91c1ff2`. O commit exato que introduziu a asserção fica **[nao verificado]**. [Teste na main:490](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/tests/test_ramo2_heranca_vao.py:490) · [Motor na main:3146](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:3146) · [PROMPTS.md:3328](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3328) · [RELATO-ARQUIVO.md:58104](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/RELATO-ARQUIVO.md:58104)

**Caminho de produção.** Sim, o ramo é alcançável quando o pareador entrega dois períodos fechados, a cauda herda o dia e ambos entram no cálculo normal do 12x36. O fechamento passa vínculo e colaborador ao motor. O mock atual é fiel à **chave por dia** e fixa os **120 min** sem consultar o cadastro real. O juiz de produção lê e memoriza o previsto do dia. Quem o desconta pela segunda vez é `Motor12x36.calcular_periodo`, chamado uma vez para cada par. Ele faz `(240 − 120) × 2 = 240 min`, e o DSR recebe **4 h** com divisor de um dia. O anexo reproduz o teste. Ocorrência e frequência desse caminho em produção ficam **[nao verificado]**. [fechamento.py:414](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:414) · [motor_calculo_v2.py:2811](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:2811) · [Teste atual:509](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/tests/test_ramo2_heranca_vao.py:509) · [motor_calculo_v2.py:1449](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:1449) · [motor_calculo_v2.py:3275](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3275)

**Escopo.** A asserção de 2 h e o desconto por par já estavam na main `6d4b3f393`. O uso do dia herdado na consulta ao previsto expôs a duplicação. A correção da HE diária do 12x36 cabe em **obra própria**, pois o aval da PAR cobre pareamento, C9 e tratamento da cauda na janela. O teste da herança deve acompanhar a correção da origem do número. [Teste na main:498](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/tests/test_ramo2_heranca_vao.py:498) · [Motor na main:3151](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:3151) · [PROMPTS.md:2852](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:2852) · [PROMPTS.md:3667](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3667)

## 12/12 13:13 · sessao d3ae037265d3 · CODEX-ESTADO-VIGIA-CAI · construtor · origem=Code

RESUMO: verde 1 | proximo: Code rodar o selo completo | onde: bin/tests/test_codex_estado_evento.sh:93

Na cópia, `CODEX_MIN_S` conta do fim da última execução por evento. A espera ocorre uma vez, sob o lock existente. O timestamp é gravado num único ponto, inclusive quando o evento termina sem resposta nova. [bin/codex_estado.sh:62](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:62)

O bloco 6b rodou isolado. Ficou vermelho na base (`rc=1`), verde com a correção (`rc=0`) e vermelho com o mutante (`rc=1`). Com o relógio fixo, as duas execuções retornaram «sem resposta final nova». Na base e no mutante, a segunda pediu zero esperas. Com a correção, pediu uma espera de 3 s. [bin/tests/test_codex_estado_evento.sh:93](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/tests/test_codex_estado_evento.sh:93) [nao verificado]

O selo vizinho passou. A checagem isolada de `--gerar` confirmou que o hash igual preserva o arquivo e que o modo sai antes de criar estado de evento. [bin/tests/test_codex_estado.sh:122](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/tests/test_codex_estado.sh:122) · [bin/codex_estado.sh:33](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:33) · [bin/codex_estado.sh:54](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:54) [nao verificado]

O selo completo ficou [nao verificado]. A preparação executa `git commit` e `git push` no repositório sintético. Este é o comando para o Code rodar a partir da raiz da cópia. [bin/tests/test_codex_estado_evento.sh:49](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/tests/test_codex_estado_evento.sh:49) [nao verificado]

```bash
TMPDIR="$PWD/bin" PYTHONDONTWRITEBYTECODE=1 bash bin/tests/test_codex_estado_evento.sh
```

O mutante volta a ler `ultimo_push` e só atualiza o timestamp após `git push` bem-sucedido. O diff abaixo foi aplicado com `git apply` para o RED e revertido na cópia. [bin/codex_estado.sh:65](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:65) · [bin/codex_estado.sh:91](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:91) [nao verificado]

```diff
--- a/bin/codex_estado.sh
+++ b/bin/codex_estado.sh
@@ -62,13 +62,12 @@
 exec 9>"$EST/relato.lock"
 flock -w 600 9 || { echo "codex_estado: lock ocupado ha mais de 10 min"; exit 1; }
 
-ult=$(cat "$EST/ultima_execucao" 2>/dev/null || echo 0)
+ult=$(cat "$EST/ultimo_push" 2>/dev/null || echo 0)
 falta=$(( ult + MIN_S - $(date +%s) ))
 [ "$falta" -gt 0 ] && sleep "$falta"       # debounce: uma espera, e o que chegou nesse meio tempo entra junto
 
 T=
 trap '
-  date +%s > "$EST/ultima_execucao"
   if [ -n "$T" ]; then rm -rf "${T:?}"; fi
 ' EXIT
 [ -d "$DEST/.git" ] || { echo "codex_estado: $DEST nao e um repo git"; exit 1; }
@@ -89,5 +88,6 @@
 fi
 git commit -q -m "codex-estado $(date '+%d/%m %H:%M') -- CODEX-ESTADO (evento, sem nome/CPF)" -- CODEX-ESTADO.md || exit 1 [nao verificado]
 git push -q origin HEAD || exit 1 [nao verificado]
+date +%s > "$EST/ultimo_push"
 echo "$H" > "$EST/ultimo_bruto"
 echo "codex_estado: publicado em $(git log --oneline -1 | cut -c1-9)" [nao verificado]
```

## 12/12 13:13 · sessao 495aedc5c1f4 · RETRATO-CAI-NO-LINK · construtor · origem=Code

RESUMO: achado | proximo: Code roda o recorte de 26, o Ruff e os quatro mutantes | onde: app/folha/tests/test_retrato_destinos_no_core.py:62

Na c1, `super().setUp()` abria o relógio de `FatosE3` em `AGORA`. Em seguida, `enterContext` abria o relógio de `AGORA + 3 dias` e agendava seu fechamento em `doCleanups`. O `tearDown` da base rodava primeiro e retirava da pilha o relógio interno. Depois, o cleanup tentava restaurar o relógio externo pela instância interna, que não tinha `fake_names`, conforme o traceback fornecido. (`app/chamados/tests/e3_fixtures.py:13`, `74dc9492a:app/folha/tests/test_retrato_destinos_no_core.py:38`)

Na c2, a ordem é **abre base → abre caso → prepara e executa o caso → fecha caso → fecha base**. Cada método usa `@freeze_time(agora)` com `agora = AGORA + timedelta(days=3)`. O lambda também passou a capturar `porta=porta` por iteração. O diff ficou restrito a esse arquivo de teste, com os mesmos oito casos e as mesmas asserções. (`app/folha/tests/test_retrato_destinos_no_core.py:32`, `:62`, `:93`, `:139`, `:230`)

**Labels do recorte**

- `folha.tests.test_retrato_destinos_no_core` — 8 casos. Os dois afetados são `LavraESondaNoCoreTest.test_RED_lavra_atualiza_a_foto_com_o_destino_da_central_no_core` e `LavraESondaNoCoreTest.test_RED_sonda_no_core_mede_o_mesmo_estado_da_gaveta`. (`app/folha/tests/test_retrato_destinos_no_core.py:63`, `:94`, `:139`)
- `folha.tests.test_os6_botao_do_dia_c2` — 18 casos em memória, todos passaram com `unittest`. Sintaxe e `git diff --check` também passaram. Os oito casos Django, o Ruff e a execução dos mutantes ficam **[nao verificado]**. (`app/folha/tests/test_os6_botao_do_dia_c2.py:1`, `app/folha/tests/test_retrato_destinos_no_core.py:31`, `app/ruff.toml:5`)

**Os quatro mutantes seguem válidos por leitura**

1. **Repor `href` na publicação.** `test_RED_lavra_atualiza_a_foto_com_o_destino_da_central_no_core` deve falhar quando o publicador tentar resolver `chamados` no core. O teste de classe também exige a ausência de `href`. (`app/chamados/services/tarefa_do_dia.py:908`, `app/config/urls_core.py:4`, `app/folha/tests/test_retrato_destinos_no_core.py:80`, `:150`)

   ```diff
   --- a/app/chamados/services/tarefa_do_dia.py
   +++ b/app/chamados/services/tarefa_do_dia.py
   @@ -911,4 +911,5 @@
       endereco = dict(destino, args=list(destino.get('args', ())), consulta=consulta,
                       data=str(dia) if dia is not None else None)
       endereco.pop('href', None)
   +    endereco['href'] = _href_do_endereco(endereco)
       return endereco
   ```

2. **Ignorar o `href` antigo.** `test_RED_endereco_com_href_lavrado_e_lido_sem_resolver_a_rota` deve falhar ao tentar resolver a rota no core em vez de devolver o endereço gravado. (`app/chamados/services/tarefa_do_dia.py:1154`, `app/folha/tests/test_retrato_destinos_no_core.py:164`, `:172`)

   ```diff
   --- a/app/chamados/services/tarefa_do_dia.py
   +++ b/app/chamados/services/tarefa_do_dia.py
   @@ -1154,5 +1154,2 @@
    def _href_do_endereco(destino):
   -    if 'href' in destino:
   -        return destino['href']
   -
       from urllib.parse import urlencode
   ```

3. **Retirar a consulta da chave.** `test_RED_chave_iguala_formatos_e_distingue_a_consulta` deve falhar no `assertNotEqual`, pois as duas consultas passam a gerar a mesma chave. (`app/chamados/services/tarefa_do_dia.py:1181`, `app/folha/tests/test_retrato_destinos_no_core.py:213`)

   ```diff
   --- a/app/chamados/services/tarefa_do_dia.py
   +++ b/app/chamados/services/tarefa_do_dia.py
   @@ -1180,3 +1180,2 @@
       args = tuple(str(valor) for valor in destino.get('args', ()))
   -    consulta = tuple(sorted((str(chave), str(valor)) for chave, valor in destino.get('consulta', {}).items()))
   -    return str(data) if data is not None else None, str(destino['rota']), args, consulta
   +    return str(data) if data is not None else None, str(destino['rota']), args
   ```

4. **Fazer a sonda materializar botões.** `test_RED_sonda_no_core_mede_o_mesmo_estado_da_gaveta` deve falhar ao resolver a rota do botão da Central durante a chamada da sonda no core. (`app/folha/management/commands/sondar_botoes_do_retrato.py:69`, `app/folha/retrato_folha.py:1049`, `:1059`, `app/folha/tests/test_retrato_destinos_no_core.py:107`, `:112`)

   ```diff
   --- a/app/folha/management/commands/sondar_botoes_do_retrato.py
   +++ b/app/folha/management/commands/sondar_botoes_do_retrato.py
   @@ -69,3 +69,3 @@
                   _, dias = portas_e_dias_da_linha(linha, colab=colab, agora=agora,
   -                                                 usuario=usuario, pode_abrir=pode_abrir, somente_estados=True)
   +                                                 usuario=usuario, pode_abrir=pode_abrir)
                   dias_lidos.update({(cid, data): dia for data, dia in dias.items()})
   ```

**Reversão da c1 após nova lavra.** Ao processar um destino gravado no formato novo, o leitor anterior pode levantar `KeyError: 'href'` na deduplicação ou na montagem do botão, porque ambos acessavam a chave diretamente. Efeito deduzido do código da cópia. (`app/chamados/services/tarefa_do_dia.py:913`, `74dc9492a^:app/chamados/services/tarefa_do_dia.py:1157`, `:1168`)

## 12/12 13:10 · sessao 58ab4a3f4522 · MAPA-LIGADO-1212-1306 · censo · origem=Code

RESUMO: bloqueia 2 | proximo: validar a inteira com coverage nas duas pistas e conferir o diff da PAR sobre a main | onde: bin/pista_certifica.sh:88, bin/suite_impacto.py:101

Os dois bloqueios do aceite literal são a ligação da inteira instrumentada ao protocolo de pouso, incluindo a entrega do mapa, e o recorte da PAR enquanto seu diff contiver templates. O gerador atual passa uma opção que o certificador recusa. Um mapa fresco resolve a ausência do arquivo, mas a regra de template ainda devolve `INTEIRA`. [bin/suite_impacto_mapa.py:476](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/bin/suite_impacto_mapa.py:476) · [bin/pista_certifica.sh:88](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/bin/pista_certifica.sh:88) · [bin/suite_impacto.py:93](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/bin/suite_impacto.py:93)

### 1. Caminho da inteira de pouso [nao verificado]

- **Pouso de raia.** A sessão chama o `bin/suite.sh` da própria candidata, com `--dir` e `--motivo "pouso <OBRA>"`. A porta exige cópia limpa, publica `refs/pista/<sha>`, pede o job com todas as `LABELS` e colhe `espera` e `log` no host que aceitou. Vaga imediata prioriza `pista3`, depois `pista` (pista 2, srv-glpi). Com ambas cheias, vence a menor estimativa até 1.800 s, ou o `--espera` menor. A conta usa duas vagas por host. `--parallel` aceita 1–8. Vermelho de teste sai 1. A rota do pouso recusa com 71 quando fica sem pista, e só tenta o outro host nas classes de infra previstas. `bin/suite.sh:367–390, :496–547, :551–606, :636–669, :790–827`, `app/docs/PROMPTS.md:2811`.
- **Executor e recursos.** O runner padrão de `config.settings.ci` é `RunnerComQuarentena`. O cliente remoto envia SHA, labels e paralelo explícito quando informado. Cpuset, limite de memória, trava interna, paralelo padrão e teto de execução de cada lançador remoto estão **[nao verificado]**. As duas vagas e o teto de fila são do roteador. Na VM, o caminho comum usa Docker com cpuset `4-7`, quota de 4 CPUs, `2g` por container, paralelo padrão 4 e `flock` em `/tmp/juliani_db_test.lock`, com espera padrão de 3.600 s. Essa espera limita a aquisição da trava. `bin/suite.sh:191–205, :589–606, :665–669, :887–896`, `app/config/settings/ci.py:40`, `bin/recursos.sh:40–41, :61–81`, `bin/trava_teste.sh:21–42`.
- **Integrador, esteira e timers.** O timer do integrador dispara a cada 5 min. O integrador pega `/tmp/integrador.lock`, a trava de raia, `/tmp/cadeia.lock` e `/tmp/regua.lock`. A inteira do lote passa por `regua.sh --force`, no Docker da VM, com CI, paralelo 4 e `trava_teste.sh`. O `pre-push` tem execução própria sob a mesma trava e reaproveita o carimbo quando a árvore confere. `bin/esteira.sh` lê o estado. O timer da esteira chama o vigia de fila, e os timers de teto ajustam as vagas das cadeias. O desligamento do integrador tem unidade separada. Ativação efetiva dessas unidades **[nao verificado]**. `bin/hasner-integrador.timer:6`, `bin/integrador.sh:9–10, :31–52`, `bin/trava.sh:57–70`, `app/core/integrador_lote.py:367–381, :637–640`, `bin/regua.sh:165–179`, `bin/pre-push.sh:52–74, :142–145, :184–198`, `bin/esteira.sh:2–19`, `bin/hasner-esteira.service:15`, `bin/esteira_teto.sh:36–53`, `bin/hasner-integrador-off.service:8–9`.
- **Ponto de ligação.** O gerador entra no comando que o lançador executa dentro do job de pouso, no lugar do `manage.py test` comum. Ele já executa todas as labels com `coverage`, registra o inventário pós-quarentena pelo `RunnerComMapa`, exige `HASNER_SHA` e aceita `--motivo "pre-opus <OBRA>"`. Seu `timeout` de 7.200 s, com 30 s até `KILL`, cobre o subprocesso da suíte. A combinação e a gravação vêm depois. A receita da imagem instala `coverage==7.15.0`. A presença nas imagens efetivamente usadas pelas duas pistas está **[nao verificado]**. A igualdade de camadas dá a prova por job quando a imagem de referência tiver o pacote confirmado. `bin/suite_impacto_mapa.py:449–527`, `bin/suite_impacto_runner.py:5–14`, `app/requirements.txt:12`, `app/Dockerfile:37–38`, `bin/pista_certifica.sh:48–52`.
- **Veredito.** O contrato atual lê log e recibo do mesmo job, camadas, SHA, todas as labels, `Found − QUARENTENA-PODADO = Ran`, rc e `oom=0`. A ligação direta do gerador falha porque o teste imprime o argv real e `--testrunner` fica fora da lista aceita. O menor ajuste é selecionar `RunnerComMapa` no CI pelo ambiente de descoberta que o gerador já fornece e manter o argv aceito. Uma falha de geração após o Django verde precisa aparecer como falha do mapa, com o resultado dos testes identificável. `app/core/tests/test_ambiente_do_run.py:30–56`, `app/config/settings/ci.py:40`, `bin/pista_certifica.sh:48–114`, `bin/suite_impacto_mapa.py:472–505`, `bin/suite.sh:790–805`.

### 2. SHA da candidata e SHA pousado

`decidir()` primeiro valida o TSV `impacto-v6`, a cobertura e a idade de 0 a 86.400 s, inclusive. Depois exige uma candidata Git limpa, resolve o SHA exato do cabeçalho e roda `git diff --name-status -z --find-renames <mapa> <HEAD> --`. **Nesta cópia, ele verifica existência do commit, sem testar ancestralidade.** Um SHA de ramo divergente disponível chega à classificação pelo diff. O aval pede ancestralidade. Para cumprir isso sem alterar o leitor, publique o SHA pousado na `main` e confirme que a candidata seguinte contém esse commit. `x_aval.txt:1` (anexo), `bin/suite_impacto.py:18–71, :187–217`.

A pista mede e registra o SHA da candidata. Se o merge pousado tiver **a mesma árvore**, o publicador pode trocar somente o SHA do cabeçalho pelo SHA do merge, preservando a idade e os registros medidos. A prova de pista continua vinculada ao SHA executado. Com árvore diferente, recomponha a candidata sobre a `main` e certifique a árvore que de fato vai pousar. Se a diferença só for descoberta depois, o artefato fica inelegível para promoção. `bin/suite_impacto_mapa.py:437–445, :449–459, :501–505`, `bin/pista_certifica.sh:54–56`, `.claude/skills/raias-e-pouso/SKILL.md:41–48`.

### 3. Publicação

Hoje, o gerador só grava no destino que recebe, e `suite.sh` só recolhe log e recibo. Um transporte remoto de TSV já disponível está **[nao verificado]**. No desenho proposto, o coletor existente traz o artefato do mesmo `host/job/SHA` certificado para um temporário. O **lançador de pouso existente** promove esse artefato depois do merge e do deploy bem-sucedido, dentro da serialização da árvore. Confere o `HEAD` da `main`, a árvore certificada, o cabeçalho e a idade, grava um temporário no diretório final com leitura para o usuário da volta e faz `os.replace` para `logs/suite_impacto/mapa.tsv`. Isso mantém a sequência merge → commit → deploy. `bin/suite.sh:680–690, :758–797`, `bin/suite_impacto_mapa.py:437–445`, `bin/trava.sh:57–70`, `app/docs/MODO-CHAT-CODEX.md:60–68`.

Uma volta já lendo recebe o arquivo antigo inteiro ou o novo inteiro. A seleção feita vale para aquela volta. Em dois pousos seguidos, cada promoção exige o `HEAD` correspondente, de modo que uma coleta atrasada do primeiro não substitui o mapa do segundo. Em comboio com uma só certificação, só é elegível o commit cuja árvore corresponde àquela prova. Inteira vermelha, deploy revertido ou mapa inválido preservam o último mapa válido, que expira pela regra normal. `bin/suite_impacto.py:34–45, :267–289`, `bin/suite.sh:790–805`, `.claude/skills/raias-e-pouso/SKILL.md:41–48, :62–65`.

### 4. Validade e geração noturna

**Se os pousos bastam para manter 24 h no mês: [nao verificado].** O anexo dá 36 ocorrências de `INTEIRA <-`, mas não traz a série de horários dos pousos verdes. O RELATO registra, por exemplo, dois merges no mesmo pouso às 17:20. Isso prova o agrupamento, não o maior intervalo do mês. Para fechar a conta, cruze os merges `first-parent` com o fim das inteiras verdes e calcule a idade do mapa que estaria disponível no início de cada volta. A idade nasce na geração, antes da publicação. `x_aval.txt:1` (anexo), `app/docs/RELATO.md:628`, `bin/suite_impacto_estado.py:38–44`, `bin/suite_impacto_mapa.py:504`.

Se a série mostrar lacuna, o cron existente é `vigia_arvore.sh`, de hora em hora no `:05`, inclusive às `00:05`. O menor uso é substituir a corrida que ele já faria quando o mapa estiver perto de vencer e o retrato for comprovadamente o `HEAD` da `main`. Hoje ele pode usar `rsync` da árvore viva ou cair no retrato do último commit. Só o retrato com identidade comprovada serve para publicação. Reaproveitado na VM, o custo é o acréscimo de tempo com coverage enquanto ocupa a mesma trava, com paralelo 2 e banco próprio. Pela rota remota, ocupa uma vaga pelo tempo da corrida instrumentada. O orçamento declarado do vigia é de 3.300 s, sujeito à medida versionada. A duração adicional e a instalação efetiva do cron estão **[nao verificado]**. `app/config/crons.py:112–139, :159–160, :292–296`, `bin/vigia_arvore.sh:24–25, :36–59, :71–88`, `bin/suite.sh:514–546`.

### 5. Leitores a partir de uma worktree

- `volta_intermediaria.sh` chama o `suite.sh` da **raiz do script invocado** e passa a worktree como candidata. `suite.sh --volta` chama `vizinhos_da_volta.py` dessa mesma raiz. O seletor usa `SUITE_IMPACTO_MAPA` quando fornecido. Por padrão, resolve `logs/suite_impacto/mapa.tsv` ao lado do seu próprio `bin/`. Chamando a porta da `main` com `--dir <wt>`, a PAR acha o mapa da `main`. Chamando a porta de dentro da `wt`, procura nos `logs/` da `wt`. `bin/volta_intermediaria.sh:12–21, :37–49`, `bin/suite.sh:37, :255–277`, `bin/vizinhos_da_volta.py:27–39`.
- `suite_impacto_estado.py` lê `logs/suites.log`, `logs/suite_impacto/janelas.tsv` e os merges de `main`, todos pela raiz recebida. `gerar_estado.py` repassa a raiz que `relato.sh` lhe dá. Esse par mostra a métrica de inteiras por pouso. O mapa é lido pelo seletor da volta. `bin/suite_impacto_estado.py:14–60`, `bin/gerar_estado.py:321–324`, `bin/relato.sh:22, :53`.
- Há uma volta real da PAR registrada com mapa ausente e selo de host vermelho. Mesmo com mapa elegível, o selo pode encerrar a volta antes do Django. O RELATO registra a falha de `crontab -l` dentro do `bwrap`. O resultado desse selo na próxima volta **[nao verificado]**. `app/docs/RELATO.md:345, :1378`, `bin/suite_impacto.py:272–289`, `bin/suite_impacto_host.sh:36–55`, `bin/tests/test_alarme_vigia_a_sessao.sh:31–37`.

### 6. PAR-PELO-TURNO

Com o mapa ausente, a primeira razão é `mapa ausente ou ilegível`. Com mapa válido e commit disponível, **o diff com templates informado no enunciado devolve `INTEIRA` por `template`**, salvo se uma classe impeditiva aparecer antes na ordem do diff. A base informada, `983d7c874b56`, e o inventário exato do delta da `wt` estão **[nao verificado]** por Git nesta cópia. Traga a `main` para a candidata e confira que ela contém o SHA publicado. Isso retira do diff mudanças da `main` já incorporadas. Templates próprios que restarem continuam pedindo inteira, assim como `bin/`, migrations, settings, fixtures, `conftest`, Python novo/apagado/renomeado e alterações sem cobertura rastreável. A próxima volta só pode provar redução se o seu diff real passar por essas guardas. `bin/suite_impacto.py:34–45, :93–124, :187–217, :231–263`, `bin/tests/test_suite_impacto.py:746`.

### 7. Custo de coverage

**Sobrecusto da inteira instrumentada: [nao verificado].** Há registro histórico de **1.471 s** para uma geração vermelha com 12.731 testes. A comum citada no mesmo registro rodou outro SHA e 13.521 testes. Os ~22 min do aval são referência da volta inteira. Para medir o delta, faça um A/B de diagnóstico fora do ato de pouso, no mesmo SHA, host, imagem, banco de teste, labels, paralelo e carga comparável. Compare duração de execução e de fila separadamente, pico de memória, OOM, `Found`, podados, `Ran`, rc e tempo total até o TSV. O gerador já emite `MAPA: tempo_s=`. `app/docs/RELATO-ARQUIVO.md:47926–47928`, `x_aval.txt:1` (anexo), `bin/suite_impacto_mapa.py:453–505`, `bin/suite.sh:374–376`.

### 8. Estado da obra mãe

O seletor, o gerador, os selos e o leitor do ESTADO existem. O efeito que ficou faltando foi o **mapa publicado, o recorte real e a medição operacional antes × depois**. O aval registra três gerações de 30/10, nenhum `mapa.tsv` e 36 voltas `INTEIRA <-`. O RELATO registra a falta de escritor operacional de `logs/suites.log`. O anexo da mãe para no c17, com c16 vermelho pelos 15 `CronNaoCabe`, seis bloqueios do verificador e aceite pendente. O RELATO continua até c22 e registra o congelamento por `CORRIGE-NOITE-0512-1050`. Isso documenta por que a rodada de recibos parou. Um motivo escrito específico para o gerador ter ficado sem chamador está **[nao verificado]**. `x_aval.txt:1` e `x_proximo_mae.txt:1–5` (anexos), `app/docs/RELATO.md:2500–2504, :2741–2749, :2836–2837`, `app/docs/PROMPTS.md:3515, :3529`.

### 9. Colisões e lista fechada

- **CRON-NAO-CABE** tem colisão demonstrada no verde da inteira. O RELATO distingue a prorrogação da marca `CRON-15`, pousada como `9fff11652` com prazo até 12/12 às 23:59, da cura de origem, ainda pendente no registro citado. O estado no ar depois desse registro está **[nao verificado]**. `app/docs/RELATO.md:1357–1358, :2746`.
- **PETREA-CODEX.** `pista_certifica.sh`, `deploy.sh`, `pre-push.sh` e `codex_pergunta.sh` estão entre os 12 da lista fechada. A regra alcança os selos de `bin/tests/` que nomeiam esses arquivos, além das restrições a `CLAUDE.md`, `.claude/` e `.git*`. `suite.sh` e os módulos do mapa são `bin/` comum. `app/config/crons.py` também é barrado pelo inventário do Codex. O desenho cabe no lançador de pouso, no coletor e no gerador existentes, com a alternativa noturna no script que o cron já chama. `CLAUDE.md:284–293`, `bin/codex_pergunta.sh:293–302, :895`.
- **SELO-SO-QUANDO-MUDA, DIETA-CODEX e LIMPEZA-1/2.** Deltas e estado em voo **[nao verificado]**. Os pontos concretos para cruzar são a chamada dos selos de host, a raiz usada pela cópia do Codex e a retenção do TSV e dos temporários por job. A lei de raia pede confronto por arquivo em comum. `bin/suite_impacto.py:275–282`, `bin/codex_pergunta.sh:33–40`, `bin/vizinhos_da_volta.py:27–33`, `.claude/skills/raias-e-pouso/SKILL.md:36–38`.

### 10. Menor desenho e RED

1. Ligue o gerador como a única inteira dentro do job existente. Prove nas duas rotas aceitas que o runner efetivo é `RunnerComMapa`, que a contagem pós-quarentena bate e que o certificador atual dá rc 0. Recolha o TSV pelo mesmo job e promova-o no lançador existente após o pouso confirmado. Reserve o vigia horário para lacuna demonstrada. `bin/suite_impacto_runner.py:5–14`, `bin/suite_impacto_mapa.py:476–505`, `bin/pista_certifica.sh:73–114`, `app/config/crons.py:292–296`.
2. Faça **RED-CERTO por regra** na porta real, com falha pela asserção esperada na base e mutante morto. Cubra execução única, certificação do argv, recusa de job/SHA/árvore trocados, vermelho que preserva o mapa anterior, leitura durante a troca e chegada tardia do primeiro de dois pousos. No leitor existente, prove recorte de uma mudança Python coberta e `INTEIRA` para template e mapa vencido. `app/docs/PROMPTS.md:3224–3225`, `bin/pista_certifica.sh:73–114`, `bin/suite_impacto.py:34–45, :93–124, :199–264`, `bin/tests/test_suite_impacto.py:729–747`.
3. Registre no RELATO o primeiro efeito real com SHA publicado, idade, motivo da seleção, `Ran` e `tempo_s` antes × depois. Para a PAR, o aceite de recorte depende de um delta real elegível. Enquanto houver template no delta, o resultado correto é `INTEIRA`, mesmo com o mapa publicado. `bin/suite_impacto.py:101–102, :263–289`, `bin/volta_intermediaria.sh:53–73`, `x_aval.txt:1` (anexo).

**Perguntas de lei — nenhuma.** O aval e as regras escritas já determinam a árvore que precisa de prova, a validade e a queda para `INTEIRA`. O censo foi só por leitura. A execução nas pistas e o aceite real da PAR seguem **[nao verificado]**. `x_aval.txt:1` (anexo), `.claude/skills/raias-e-pouso/SKILL.md:41–48`, `bin/suite_impacto.py:34–45, :93–124`.

## 12/12 13:09 · sessao 5e636c864527 · RELATO-ENXUTO-1212-1305 · censo · origem=Code

RESUMO: achado 4 | proximo: adaptar leitores e provar a virada antes de mover o diário | onde: bin/rc_sem_colher.py:891

Os quatro achados são marcas históricas que somem do juiz, linhas cujo dia não está gravado, escritores com travas diferentes e um timer que hoje commita no repositório **público**. A cópia tem 8.523 linhas e 2.810.176 bytes no `RELATO.md`. A sonda de 12/12 tem 10.531 linhas e 3.304.725 bytes, com 5.833 linhas de diário e 4.002 com `colhido` ou `superado`. São duas bases de comparação. [bin/rc_sem_colher.py:891] [bin/colher_rc.py:96] [bin/colher_rc.py:146] [app/core/esteira_vigia.py:843] [bin/relato.sh:243] [app/docs/RELATO.md:8523] [x_medida.txt:1–3] [nao verificado]

## 1. Leitores

### Não muda ao mover o diário, preservados o topo e suas âncoras

| Leitor | O que efetivamente lê |
|---|---|
| **`hook_stop_fila1`** | A faixa inicial de censo, as duas primeiras linhas úteis e, para estacionar obras, o bloco inteiro. O bloco termina na primeira `## ` ou num `# RELATO` após uma linha útil. `- HH:MM` **não** termina o bloco. O juiz ignora `RESPONDIDA por` e casa o ID inteiro nas travas de `!` e `lei:`. [bin/hook_stop_fila1.py:518–569] [bin/hook_stop_fila1.py:1755–1777] |
| **`disjuntor`, B3 e censo** | B3 lê o arquivo inteiro duas vezes para conferir bytes, inode, tamanho e mtime, mas decide pela janela e pelo bloco do topo. O censo relê só a faixa. **A exceção são as respostas de desenho ainda elegíveis para soltar o B3**, tratadas abaixo. [bin/disjuntor.py:1224–1245] [bin/disjuntor.py:1121–1139] [bin/disjuntor.py:354–357] |
| **`alarme_sessao_ociosa`, `handoff_sessao`, `disco_estado`** | O alarme delega ao Stop as travas vigentes e o censo. Handoff usa o mesmo bloco, filtra `PAREI`/`lei:`/`!:` e imprime até quatro linhas, mais o disco à parte. Disco procura `AVISO:`/`PAREI: ! DISCO-VIGIA` pelo regex próprio dentro do bloco e preserva a janela de duas linhas. [bin/alarme_sessao_ociosa.py:134–147] [bin/handoff_sessao.sh:94–125] [bin/disco_estado.py:378] [bin/disco_estado.py:413–446] |
| **`esteira_vigia`, `gerar_cortes`, `deploy_agendado`** | Leem para editar. O vigia ancora em `## ALARMES DA ESTEIRA` e recria a seção na primeira `## ` quando preciso. Cortes troca o bloco entre os dois marcadores `SEUS-CORTES`, com aviso e reinserção antes da primeira `## ` se eles sumirem. Deploy agendado usa `## DEPLOYS AGENDADOS`, com alternativa `## NO AR HOJE` ou fim do arquivo. Preservar as âncoras mantém a inserção. A tabela de cortes é registro vivo. [app/core/esteira_vigia.py:899–916] [bin/gerar_cortes.py:114–136] [bin/deploy_agendado.sh:31–46] | [nao verificado]
| **`gerar_estado` e `eval/`** | Para os pontos em questão, `gerar_estado` lê a trilha do disjuntor e a foto de disco. A menção ao RELATO na saída é texto do painel. O `eval/noturno.py` escreve seu próprio `runs/relatorio_<data>.md`. Outro leitor de RELATO em `eval/` **[nao verificado]**. [bin/gerar_estado.py:227] [bin/gerar_estado.py:295–322] [bin/disjuntor.py:4402–4426] [eval/noturno.py:108–115] |
| **`.claude/` e selos de estrutura** | O `Stop`, `PreToolUse` e `PreCompact` chegam aos leitores acima. `SessionStart` imprime o handoff. `test_cortes_registrados` exige o marcador no arquivo vivo. `test_no_relato_tem_secao_pinada`, `test_disco_estado`, `test_handoff_sessao` e `test_parei_estaciona_so_a_obra` exercitam estrutura ou cópias de teste. [‎.claude/settings.json:3–68] [bin/tests/test_cortes_registrados.sh:18] [app/core/tests/test_no_relato_tem_secao_pinada.py:44–89] [bin/tests/test_disco_estado.sh:492–537] [bin/tests/test_handoff_sessao.sh] [bin/tests/test_parei_estaciona_so_a_obra.sh:275–302] | [nao verificado]

### Precisa ler o histórico e perde cobertura se a rotação vier primeiro

| Leitor | Forma e quebra esperada |
|---|---|
| **`rc_sem_colher` e `colher_rc`** | O juiz varre o texto inteiro com regex ancorada em `- HH:MM colhido\|superado OBRA caminho.rc (HH:MM…)`. Para obra, a chave é **obra, caminho, hora do mtime do RC**. Para recibo de aval, o juiz agrega **aval e hora**, inclusive a forma `avais/<AVAL>/`. Sem a marca de ontem, pode emitir `RC SEM COLHER` para um RC ainda vivo, ou deixar de emitir `RC SEM PROXIMA`. `colher_rc` usa as mesmas marcas para evitar repetir a colheita ou aceitar outro tipo para a chave. `OCIOSA` e `ESPERANDO` continuam a usar só o topo vivo. [bin/rc_sem_colher.py:155–215] [bin/rc_sem_colher.py:487–529] [bin/rc_sem_colher.py:576–601] [bin/rc_sem_colher.py:766–808] [bin/colher_rc.py:86–133] |
| **`disjuntor`, despacho e resposta B3** | `_despacho_excecao` varre o arquivo inteiro, sem filtro de data, por `DESPACHO <obra>:` com `sonnet` e `rc 75` ou falha do Codex. Se a linha migrar, a exceção passa a ser negada como se o despacho faltasse. B3 é diferente. Lê respostas **no topo**, casa obra, hash e aval posterior ao disparo e à última reprovação, e exige que a pergunta não siga aberta. Arquivar uma resposta ainda elegível pode manter a obra travada. Reabrir todo o histórico ao B3 pode ressuscitar uma resposta velha. [bin/disjuntor.py:3931–3932] [bin/disjuntor.py:4034–4066] [bin/disjuntor.py:1175–1192] [bin/disjuntor.py:1268–1295] |
| **Prova de ato no Stop, no commit e em `relato.sh`** | O checador percorre cada arquivo fornecido. Busca verbo de ato em título ou negrito e `PROVA:` na própria linha ou nas seis seguintes, com exceções da base histórica. Stop verifica a árvore, `relato_prova_no_commit.sh` extrai só `:app/docs/RELATO.md` do índice, e o publicador verifica o vivo e `RELATORIOS-PLANO.md`. Um arquivo diário novo fica fora dessas entradas e pode passar calado. Separar título e prova também pode criar uma recusa indevida. Instalação do `pre-commit` vivo **[nao verificado]**. [bin/relato_afirma_com_prova.py:30–50] [bin/relato_afirma_com_prova.py:80–118] [bin/hook_stop_fila1.py:1828–1862] [bin/relato_prova_no_commit.sh:3–12] [bin/relato.sh:69–76] | [nao verificado]
| **`relato.sh`, raspador e selo público** | A publicação copia e raspa o `RELATO.md` inteiro. Se retido, raspa a versão já publicada. O diário retirado deixa de aparecer no espelho se os novos caminhos não entrarem na publicação. O selo de privacidade lê tudo que `git ls-files` listar no público, por arquivo. Ele detecta vazamento no que chegou, mas não detecta um dia omitido da publicação. O gist de `deploy_agendado` também recebe apenas o arquivo vivo. [bin/relato.sh:154–156] [bin/relato.sh:226–261] [bin/raspar_publico.py:19–40] [bin/tests/test_publicacao_sem_nome.sh:58–76] [bin/deploy_agendado.sh:46] | [nao verificado]
| **Selos de registro e de data** | `Fatia2RegistroTest` e o teste de contrato vizinho buscam nomes no arquivo inteiro. `test_relato_guarda_pedido_de_patch.sh` descobre leitores por AST e busca os tokens no vivo. A rotação anterior já deixou a Fatia 2 vermelha. Também pode passar pelo motivo errado se os nomes sobrarem em prosa avulsa, como em `RELATO.md:1002`, sem o registro que o selo quer guardar. `test_hora_da_secao_nao_e_futura.sh` usa `git blame`, regex `^## DD/MM HH:M[x0-9]` e `author-time` em São Paulo. Perde os títulos movidos e falha se enxergar zero. [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:236–261] [bin/tests/test_relato_guarda_pedido_de_patch.sh:261–329] [app/docs/BACKLOG.md:1915] [app/docs/RELATO.md:1002] [bin/tests/test_hora_da_secao_nao_e_futura.sh:19–55] [bin/tests/test_hora_da_secao_nao_e_futura.sh:74–77] | [nao verificado]

**`verordem`, `vercode`, `verpouso`, `vercota`.** A cópia menciona `verordem` como saída de fila, `vercode` como saída operacional, `verpouso` na regra de efeito e `vercota` nas medidas. Essas menções não demonstram abertura do RELATO. Para `vercodex`, `rito estado` prepara a consulta ao juiz e a chamada ao comando, e o próprio juiz documenta a delegação do executável externo. O contrato efetivo dos quatro executáveis, inclusive eventual leitura direta por fora do juiz, fica **[nao verificado]**. [app/docs/RELATO.md:3345] [app/docs/PROMPTS.md:3489] [.claude/skills/raias-e-pouso/SKILL.md:67–72] [app/docs/RELATO.md:3968] [bin/rito.py:86–91] [bin/rc_sem_colher.py:5–7] [nao verificado]

**`RELATO-ARQUIVO.md`.** Há remissão documental para a auditoria das leis e há registros legados de teste nele. A tentativa de helper `registro_relato.py` aparece no diário de uma worktree. Na cópia, os testes efetivos continuam abrindo só o vivo. Leitor executável direto do arquivo legado **[nao verificado]**. [app/docs/LEIS.md:33–39] [app/docs/RELATO-ARQUIVO.md:30890] [app/docs/RELATO.md:737–740] [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–261] [nao verificado]

## 2. Escritores, travas e dia

| Escritor | Escrita, trava e origem do dia | Commits diretos no RELATO privado | [nao verificado]
|---|---|---:|
| **Sessão/edição manual** | Escreve declarações, diário, marcos e arquiva pela regra. A edição manual está fora do `flock` do vigia. Uma linha só com `HH:MM` depende da evidência de quando foi escrita. [CLAUDE.md:265–282] [.claude/skills/relato-e-pendentes/SKILL.md:15–18] [app/core/esteira_vigia.py:838–844] | Quantidade **[nao verificado]** |
| **`esteira_vigia` e delegados** | `no_relato` insere no alto de ALARMES. `no_topo` insere na faixa de censo. Ambos regravam por temporário único e `os.replace`, sob `flock` exclusivo no diretório `app/docs`, até 40 tentativas de 50 ms. Vigia da árvore e esteira passam `DD/MM HH:MM`. O fabricante tem duas chamadas sem carimbo na linha. O escritor comum não acrescenta data. [app/core/esteira_vigia.py:846–931] [app/core/esteira_vigia.py:1576–1588] [bin/vigia_arvore.sh:166–183] [bin/esteira.sh:93–99] [bin/fabricante.sh:43–44] [bin/fabricante.sh:112–113] | **0** nas portas citadas |
| **`disjuntor`** | Negativa insere em ALARMES com `DD/MM HH:MM:SS` do evento. `PAREI: censo-…` vai à faixa, sem data na linha. Rearme B3 substitui a declaração por `RESPONDIDA` com dia/mês e hora **da resposta**, preserva o texto anterior e toma a trava do RELATO antes da do estado. [bin/disjuntor.py:309–328] [bin/disjuntor.py:338–357] [bin/disjuntor.py:2117–2149] [bin/disjuntor.py:2181–2197] | **0** nesses caminhos |
| **`colher_rc` via CLI ou `rito colheita`** | Regrava o arquivo e insere uma marca após a única âncora literal `# RELATO — esteira saas-hasner`, depois de publicar `PROXIMO.md`. Usa `logs/acorda/lanca.lock`, checagem de versão, temporário e `os.replace`. O `HH:MM` externo vem do argumento. O interno casa com o mtime do RC. O dia da colheita fica fora do formato. Essa trava não é o `flock` do diretório, e a checagem de versão não torna atômico o intervalo entre conferir e substituir. [bin/rito.py:41–47] [bin/colher_rc.py:66–83] [bin/colher_rc.py:86–168] | **0** |
| **`disco_estado --gravar`** | Substitui ou retira a linha viva do disco. Usa a trava e a gravação do vigia, sob a trava externa de disco. A foto tem instante da medição, mas o texto do topo não carrega data. [bin/disco_estado.py:345–358] [bin/disco_estado.py:389–446] [bin/disco_estado.py:461–474] | **0** |
| **`gerar_cortes` e `deploy_agendado`** | Ambos leem e regravam por `open(..., 'w')` fora da trava comum. Cortes usa `quando` de cada registro. Deploy insere uma linha por fatia com `date '+%d/%m %H:%M'` e atualiza o gist. O ano não consta nesse carimbo. [bin/gerar_cortes.py:74–94] [bin/gerar_cortes.py:114–152] [bin/deploy_agendado.sh:31–46] [bin/deploy_agendado.sh:68–77] | **0** nessas escritas | [nao verificado]
| **`relato.sh` e `raspar_publico.py`** | Raspam e regravam o espelho, com `logs/codex_estado/relato.lock`. `relato.sh` também aciona o escritor de disco. A data na mensagem de commit é a da publicação. [bin/relato.sh:21–36] [bin/relato.sh:48–53] [bin/raspar_publico.py:23–40] [bin/relato.sh:243–262] | **0** no privado. **0 ou 1** commit público por execução |

Para recuperar o dia antigo, use data explícita com ano comprovado, seção datada quando ela realmente delimita o registro, ou introdução da linha no histórico Git quando a evidência distinguir escrita de publicação tardia. Na cópia, há diário já na linha 191, o cabeçalho `# RELATO` só na 6529 e a primeira `## ` na 6531. Um corte por posição ou por virada de `HH:MM` atribuiria dias sem base. `_instante_da_marca` estima um instante para a régua de 15 minutos a partir do RC. Isso não prova a data da escrita. Para o que continuar indatável, proponho um bloco **SEM DATA COMPROVADA** no arquivo legado, preservando texto, ordem e multiplicidade. Recuperação individual via Git vivo **[nao verificado]**. [app/docs/RELATO.md:191] [app/docs/RELATO.md:6529–6531] [bin/rc_sem_colher.py:533–544] [bin/tests/test_hora_da_secao_nao_e_futura.sh:19–50] [x_medida.txt:2–7]

## 3. Commits e o ponto único [nao verificado]

O aval registra **1.640 commits em 12 dias** e **86% dos commits do mês só de docs**. Os oito pares da sonda somam **1.642 commits que tocam `RELATO.md`**. Autoria, divisão por escritor, diferença de dois commits e classificação dos dias ausentes **[nao verificado]**. Um `git commit` visto no handoff prova um exemplo da sessão, não uma série por autor. [x_aval.txt:1] [x_medida.txt:8] [app/docs/HANDOFF-SESSAO.md:5–7] [nao verificado]

O ponto existente para fechar o lote é **`bin/relato.sh`**, já chamado a cada cinco minutos. Para cumprir o item 3 também no privado, a escolha proposta é apurar o lote do RELATO nesse ponto, **antes** de `cd "$DEST"`, depois de fechar e conferir a foto sob a trava de escrita. Um marco/pouso pode absorver o lote primeiro. O timer commita apenas o delta restante dos caminhos declarados do relato e deixa o lote pendente se houver merge em curso. Os produtores só gravam. O ponto público existente continua com seu próprio diff e commit. A L-106 e a instrução genérica de “commit na hora” precisam registrar a exceção estrita do lote RELATO autorizada neste aval. [bin/hasner-relato.timer:4–8] [bin/hasner-relato.service:12–19] [bin/relato.sh:243–262] [app/docs/LEIS.md:132] [CLAUDE.md:281–282] [x_aval.txt:1]

## 4. Regra e arquivo legado

Trocar a frase dos **três dias** tanto na skill quanto na **L-109**. O texto novo deve dizer que o `RELATO.md` guarda o topo vivo e o dia civil corrente. Dias anteriores e registros respondidos vão para `app/docs/relato/AAAA-MM-DD.md` quando o dia estiver comprovado. `PAREI`/`lei:`/`PERGUNTA` sem resposta há mais de sete dias entram **uma vez** numa lista numerada para Ronald, com identidade estável e preservação das travas ainda vigentes. Marcos mantêm o teto de 25 linhas e a prova junto do ato. O `RELATO-ARQUIVO.md` permanece como acervo legado, inclusive a auditoria das leis e a guarda excepcional do material indatável. [‎.claude/skills/relato-e-pendentes/SKILL.md:15–18] [app/docs/LEIS.md:33–39] [app/docs/LEIS.md:135] [app/docs/LEIS.md:152] [x_aval.txt:1]

## 5. Colisões e despacho

| Obra | Colisão apurável |
|---|---|
| **DIETA-CODEX** | O aval a inclui na espera dos pousos. Há precedente de dieta cruzando `RELATO.md`, `RELATO-ARQUIVO.md` e selos. O diff em voo dessa obra **[nao verificado]**. [x_aval.txt:1] [app/docs/BACKLOG.md:1915] |
| **SELO-SO-QUANDO-MUDA** | Está na espera do aval. O diff exato **[nao verificado]**. A obra documentada `SELO-LE-O-RELATO-ROTACIONADO` tem sobreposição demonstrada com o teste da Fatia 2, a guarda de patch e o helper pretendido. [x_aval.txt:1] [app/docs/BACKLOG.md:1915] [app/docs/RELATO.md:737–740] | [nao verificado]
| **PETREA-CODEX** | O aval manda aguardar PETREA. A regra disponível aponta para `CLAUDE.md`, `codex_pergunta.sh` e `disjuntor.py`. O diff em voo sob o nome PETREA-CODEX **[nao verificado]**. [x_aval.txt:1] [CLAUDE.md:284–294] [bin/disjuntor.py:3990–4003] |
| **CRON-NAO-CABE** | Há trilha de `app/config/crons.py` para Opus e de `bin/crons_duracao.py` e selos para Codex. O timer do relato já tem unidade própria. Colisão no publicador ou na unidade desse timer **[nao verificado]**. [app/docs/BACKLOG.md:875–878] [app/docs/RELATO.md:8060–8066] [bin/hasner-relato.service:12–19] |
| **HOOK-STOP-9G** | Sobreposição em `bin/hook_stop_fila1.py` e `bin/disjuntor.py`, além do registro de configuração duplicada de Stop. A cura em voo tem escopo de leitura de transcript. O encaixe do RELATO deve partir da árvore pousada. [app/docs/PROMPTS.md:3661–3663] [app/docs/RELATO.md:1236–1238] [.claude/skills/raias-e-pouso/SKILL.md:36–48] |
| **CRON-MORTO-APARECE**, **LIMPEZA-1**, **LIMPEZA-2** | Arquivos em voo, respectivos diffs e estado de pouso **[nao verificado]**. | [nao verificado]

**Opus** constrói alterações em `hook_stop_fila1.py`, `disjuntor.py`, `raspar_publico.py` se tocado, `.claude/`, `.git*`, `CLAUDE.md` e nos selos de `bin/tests/` cujo texto nomeia arquivo ou módulo da lista fechada. A regra é aplicada ao texto da base e da worktree. `app/config/crons.py` também é barrado ao Codex e segue com Opus. **Codex construtor** pega o restante permitido, incluindo `rc_sem_colher.py`, `colher_rc.py`, `relato.sh`, `relato_afirma_com_prova.py`, `relato_prova_no_commit.sh`, `esteira_vigia.py` e testes fora da guarda. Aplicar o teste de arquivo em comum após os pousos do aval, com `PROMPTS` e `BACKLOG` fora do diff desta fatia. [bin/codex_pergunta.sh:273–303] [bin/codex_pergunta.sh:347–357] [CLAUDE.md:284–294] [.claude/skills/raias-e-pouso/SKILL.md:36–48] [x_aval.txt:1]

## 6. Menor desenho e prova

1. **Pousar primeiro a leitura compatível.** Na cópia, `linhas_do_topo` centraliza o **topo** e `marcas_datadas` centraliza o **parse das marcas**. O ponto único de **leitura do histórico** ainda não está ligado. Reaproveitar o desenho de `registro_relato.py` num módulo existente e acessível aos leitores, com três entradas físicas conhecidas pelo mesmo leitor: vivo, dias e legado. Cada consumidor conserva seu recorte. RC usa `mtime`, caminho, hora e o dia comprovado quando houver. B3 consulta só a resposta elegível da obra, mantendo fotografia, consumo e ordem temporal. Topo, censo, `PAREI` e `ESPERANDO` continuam vindo do vivo. [bin/hook_stop_fila1.py:518–569] [bin/rc_sem_colher.py:190–215] [bin/rc_sem_colher.py:891–907] [bin/disjuntor.py:1175–1192] [app/docs/RELATO.md:737–740]
2. **Unificar a escrita antes da virada.** Reusar o `flock` de `app/docs` nos caminhos hoje laterais, inclusive colheita, cortes, deploy agendado e a escrita da sessão. Manter a ordem de travas já exigida pelo B3 e definir ordem única para a composição com `lanca.lock`. Gravar o dia civil de São Paulo no momento da escrita, pelos cabeçalhos/arquivos datados, preservando o `HH:MM` e a gramática V6. Em cada rotação, preparar e validar a foto de origem e os destinos sob a mesma trava. Repetir após falha sem duplicar linhas. Só depois ativar rotação e lote pelo timer existente. [app/core/esteira_vigia.py:850–866] [bin/colher_rc.py:146–168] [bin/disjuntor.py:2138–2149] [bin/tests/test_hora_da_secao_nao_e_futura.sh:19–29] [bin/hasner-relato.service:12–19] [x_aval.txt:1] [nao verificado]
3. **Rodar os REDs por consumidor antes de mover o vivo.**
   - **RC, recibos e colheita.** Às `00:10`, RC de ontem `23:50`, marca `colhido` às `23:55` só no arquivo de ontem, sem arquivo posterior que esconda o defeito. Exigir ausência de `RC SEM COLHER`. Tirar a marca deve fazê-lo reaparecer. Exercitar `superado`, recibo de aval, `SEM PROXIMA`, repetição de `colher_rc` e RC refeito com mesmo caminho e hora em outro dia. Erro de leitura da pasta deve aparecer como erro de evidência. [bin/rc_sem_colher.py:487–544] [bin/rc_sem_colher.py:576–601] [bin/colher_rc.py:96–133]
   - **Despacho e B3.** Despacho válido só no dia anterior mantém o resultado. Obra ou causa errada continua negada. Resposta B3 elegível movida mantém o resultado e resposta já fotografada, consumida ou anterior à reprovação continua sem soltar. [bin/disjuntor.py:1175–1192] [bin/disjuntor.py:4034–4066]
   - **Prova, registro, data e publicação.** Ato novo sem `PROVA` só num dia movido precisa morder no Stop, no índice e na publicação. O par íntegro precisa passar. Pedido da Fatia 2 só no histórico passa, e os mesmos tokens em seção alheia falham. Título futuro só no dia movido continua sendo acusado pela dat

[truncado em 20000 de 21475 caracteres]

## 12/12 13:04 · sessao 01a5e7edb38a · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code valida RED, mutantes e suíte da cópia e encaminha ao opus | onde: app/docs/LEIS.md:147

Implementei a c28 nos seis arquivos autorizados. Com dia explícito, o juiz soma as pausas daquele dia, inclusive na virada. Fixo sem pausa vale zero e modo duração lê `intervalo_duracao_min`. A guarda usa esse juiz e mede a jornada bruta pelas pontas de `marcos_do_dia`. Julga os dias trabalháveis e inclui `Padrão` uma vez quando usado. Em 12x36 e 24x48, considera que qualquer dia da semana pode receber um plantão. `app/ponto/juiz_batida.py:136` · `app/escala/models.py:599`

O quadro exibe o cadastro semanal ilegível como erro do tipo. A dispensa por `intervalo_indenizavel` continua restrita ao piso de 60, com o corte `INTERVALO-ABAIXO-SIMPLES-1112-1615` citado na guarda. As fixtures da c14 ficaram nos valores da base da volta. `app/escala/models.py:584` · `app/escala/models.py:610` · `app/relatorios/pendencias.py:143` · `app/escala/tests/test_hpd_art71.py:23` · `app/escala/tests/test_intervalo_modo_hpd.py:19` · `app/ponto/tests/test_motor_escala_marcos_do_dia.py:16`

### Leitores com dia

- **Guarda de `TipoEscala`** é a única chamada de produção que agora passa dia ao juiz público. Na segunda fixa do teste, ela recebe 15 min do HPD, o save recusa e o quadro exibe `Seg, 15, 60`. `app/escala/models.py:633` · `app/escala/tests/test_hpd_art71.py:28` · `app/escala/tests/test_hpd_art71.py:38`
- **`periodos_do_dia`, no DNA livre**, passa `celula.data` à leitura histórica do template, extraída do corpo da base. O teste mantém 90 min na sexta e 60 min no sábado, mesmo com HPD de 15 min no sábado. A chamada pública sem dia também usa esse corpo histórico, com a mesma consulta, valor e fonte. `app/ponto/juiz_batida.py:143` · `app/ponto/juiz_batida.py:159` · `app/ponto/juiz_batida.py:419` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231`

A sonda em memória passou nos **33 casos** com a cura. Contra a base, a matriz datada falhou nas respostas esperadas e a regressão sem dia passou. A sonda usou os corpos do código com substitutos para Django e persistência. A suíte Django da cópia, a certificação do Code, o opus final e o efeito em produção ficam **[nao verificado]**. O Python local falhou ao importar `django.core`. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:188` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` · `app/manage.py:10` · `app/docs/LEIS.md:147`

### Mutantes

Os quatro patches passaram em `git apply --check` na raiz da cópia. Cada um derrubou os testes indicados na sonda em memória. `app/ponto/juiz_batida.py:151` · `app/escala/models.py:599` · `app/escala/models.py:633`

**1. Aceitar a lista datada só quando há mais de um par.** Morre `test_save_recusa_override_de_9h_com_15min_de_pausa`. A segunda volta a receber 60 min e o save deixa de levantar `ValidationError`. O RED contra a base aparece no teste direto do juiz, pois a guarda antiga já recusava esse caso com a própria conta. `app/escala/tests/test_hpd_art71.py:28` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:188`

```diff
diff --git a/app/ponto/juiz_batida.py b/app/ponto/juiz_batida.py
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -151,6 +151,8 @@
     pausas = tipo_escala.pausas_do_dia(dia) or ()
     total = sum(((fim.hour * 60 + fim.minute) - (inicio.hour * 60 + inicio.minute)) % 1440
                 for inicio, fim in pausas)
+    if len(pausas) <= 1:
+        return _intervalo_do_template(tipo_escala, dia)
     if total:
         return total, 'janela declarada'
     return 0, 'sem intervalo declarado'
```

**2. Omitir o dia na guarda.** Morre `test_guarda_julga_a_segunda_em_dois_weekdays_do_relogio`. Com o relógio na segunda, o quadro mostra `Seg, 30, 60` e um `Padrão` indevido. Na quinta, a linha some. `app/escala/tests/test_hpd_art71.py:118`

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -630,7 +630,7 @@
             jornada = ((hf.hour * 60 + hf.minute) - (hi.hour * 60 + hi.minute)) % (24 * 60)
             if hi == hf:
                 jornada = 24 * 60
-            declarado, fonte = intervalo_cadastrado(self, data)
+            declarado, fonte = intervalo_cadastrado(self)
             if dia is None:
                 origem = 'duracao' if self._intervalo_livre() else fonte
                 onde = 'Intervalo (%s): ' % origem
```

**3. Julgar todos os HPDs e sempre incluir `Padrão`.** Morrem `test_save_personalizada_usa_duracao_ou_janela_do_hpd`, pela recusa indevida do padrão de 13 h, e `test_guarda_valida_a_forma_e_so_julga_o_piso_do_hpd_trabalhavel`, pela ocorrência indevida na folga de terça. `app/escala/tests/test_hpd_art71.py:47` · `app/escala/tests/test_hpd_art71.py:132`

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -597,40 +597,31 @@
             raise ValidationError(mensagem)
 
     def _intervalos_para_validar(self, incluir_padrao):
-        from django.core.exceptions import ValidationError
+        from copy import copy
         from ponto.juiz_batida import intervalo_cadastrado
 
         self._validar_forma_horarios_por_dia()
         segunda = datetime.date(2026, 12, 7)
         datas = []
-        data_padrao = None
         for dia in range(7):
             data = segunda + datetime.timedelta(days=dia)
-            try:
-                trabalha = self.eh_dia_trabalho(data)
-            except ValueError as erro:
-                raise ValidationError(
-                    'Escala semanal: dias_trabalho_semana inválido (%r). Use 0=Seg..6=Dom.'
-                    % self.dias_trabalho_semana
-                ) from erro
-            # Em 12x36/24x48 a fase é do vínculo. Qualquer weekday pode receber um plantão.
-            if trabalha is False or (trabalha is None and self.tipo_ciclo not in self.CICLICOS):
-                continue
             if self._override_do_dia(data):
                 datas.append((str(dia), data))
-            elif incluir_padrao and data_padrao is None:
-                data_padrao = data
-        if data_padrao is not None:
-            datas.append((None, data_padrao))
+        if incluir_padrao:
+            datas.append((None, segunda))
 
         for dia, data in datas:
-            hi, hf, _, _ = self.marcos_do_dia(data)
+            tipo = self
+            if dia is None:
+                tipo = copy(self)
+                tipo.horarios_por_dia = None
+            hi, hf, _, _ = tipo.marcos_do_dia(data)
             if not (hi and hf):
                 continue
             jornada = ((hf.hour * 60 + hf.minute) - (hi.hour * 60 + hi.minute)) % (24 * 60)
             if hi == hf:
                 jornada = 24 * 60
-            declarado, fonte = intervalo_cadastrado(self, data)
+            declarado, fonte = intervalo_cadastrado(tipo, data)
             if dia is None:
                 origem = 'duracao' if self._intervalo_livre() else fonte
                 onde = 'Intervalo (%s): ' % origem
```

**4. Herdar a janela escalar quando o override fixo fica vazio.** Morre `test_save_fixo_sem_pausa_aceita_4h_e_recusa_5h_mesmo_se_indenizavel`. O turno de 5 h herda 60 min e passa indevidamente no save. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:75`

```diff
diff --git a/app/ponto/juiz_batida.py b/app/ponto/juiz_batida.py
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -153,6 +153,8 @@
                 for inicio, fim in pausas)
     if total:
         return total, 'janela declarada'
+    if not pausas:
+        return _intervalo_do_template(tipo_escala, dia)
     return 0, 'sem intervalo declarado'
 
 
```

## 12/12 13:00 · sessao a53ca349b0a8 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir se a origem comum esgotada deve impedir a entrega da mesma foto | onde: app/chamados/reconciliador.py:1824

### 1. Quando a absolvição é síncrona

**Há um corte para a batida que acende todos os marcos da cobrança.** O **O261-E-F1-LAMPADA-COBRADO** manda `lavrar → E2 → reconciliar` no próprio julgamento. O teste `F1EventoLampadaTest.test_RED_evento_marcos_acendem_e_o_chamado_fecha_sem_terminal_com_viva` cita esse corte e exige que `registrar_batida` já devolva o chamado fechado, sem escrita terminal com pergunta viva. O teste verifica a vitalidade pelo C6. A asserção literal de `celula_absolveu` no retorno da batida está no teste da batida aprovada, antes de `validar_pergunta`. `app/docs/PROMPTS.md:1691` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:434` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:486` · `app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:283`

**Para toda lavra comum, nenhuma regra localizada fixa os dois efeitos no mesmo ato.** A O261 e a LEI-AKITA 2 fixam a autoridade e a precedência da célula. O teste `test_MORDE_a_celula_que_ABSOLVE_assina_com_o_PROPRIO_nome` cita essa lei e chama o reconciliador depois de montar a célula já lavrada. O selo do item 6c também chama o retratador separadamente. Já o selo JUIZ-VARREDURA-3 cita a seção 4a e o O-OUTBOX e exige `celula_absolveu` depois do consumo. Assim, o “na hora” da 4a tem um caso síncrono explícito e um caminho pelo consumidor igualmente explícito. `app/docs/PROMPTS.md:1184` · `app/docs/LEIS.md:60` · `.claude/skills/crons-e-tabuleiro/SKILL.md:11` · `app/chamados/tests/test_o261_lavra_le_a_lampada.py:172` · `app/chamados/tests/test_selo_celula_absolve_o_chamado.py:1` · `app/chamados/tests/test_selo_celula_absolve_o_chamado.py:68` · `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:3` · `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:158`

### 2. O que a lei exige do diagnóstico

**Nenhuma lei localizada exige identificar a origem esgotada da lavra comum no erro do evento seguinte ou submetê-la à unidade.** O O-OUTBOX exige o `INSERT` no mesmo `atomic` da lavra e consumo idempotente. A L-060 exige vigia e alarme, e a L-061 manda o consumidor ler a célula. A exigência específica vem do **item 1 da c84**. Seu RED vai além de visibilidade. Ele exige que o evento seguinte da mesma foto fique pendente, receba `origem=<pk> esgotada` e deixe o chamado aberto. O C20 cita 4a e O-OUTBOX, mas verifica o fecho após `_consumir()`. O `True` literal é a asserção acrescentada no diff da c84. `app/docs/CORTES.md:491` · `app/docs/CORTES.md:502` · `app/docs/LEIS.md:94` · `app/ponto/tests/test_folha_online_defasagem.py:189` · `app/chamados/tests/test_c20_juiz3_outbox.py:3` · `app/chamados/tests/test_c20_juiz3_outbox.py:286`

### 3. Menor desenho

**Para reação síncrona e visibilidade operacional, os dados atuais bastam.** Restaurar `publicacao=frota is not None or em_unidade` na porta e usar `filtro_evento_morto()` para o diagnóstico da fila. O comando já mostra o total. Se precisar identificar a linha, o mesmo comando pode mostrar ID, célula, dia e erro como **evento esgotado**. A admissão e a retenção causal da fila seguem lendo `True`. Ampliar esse filtro de retenção para todo evento da mesma foto daria poder de veto também aos despertares do recompute e das perguntas. `app/ponto/portas/celula.py:1332` · `app/chamados/reconciliador.py:88` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824` · `app/chamados/management/commands/consumir_eventos_celula.py:74` · `app/ponto/nucleo.py:97` · `app/chamados/models.py:3897`

**Para preservar também o veto causal da c84, os valores já gravados são insuficientes.** A lavra comum e a frota padrão podem gravar o mesmo JSON para a mesma foto, com `True`, `estrito=False` e `despachar=True`. O hash identifica a foto, e `origem_lavra` só aparece num pedido financeiro derivado. Liberar todo `True` fora da unidade alcançaria a frota e poderia encaminhar o efeito à entrega financeira que exige unidade. `app/escala/models.py:1872` · `app/ponto/portas/celula.py:135` · `app/ponto/portas/celula.py:1152` · `app/ponto/portas/celula.py:1184` · `app/ponto/portas/celula.py:1225` · `app/ponto/portas/celula.py:1245` · `app/chamados/reconciliador.py:106` · `app/chamados/reconciliador.py:127`

Se o veto causal for escolhido, o menor desenho exato **para eventos novos** é um terceiro valor na chave existente `politica_lavra.publicacao`. A porta já conhece `frota` e `em_unidade` ao escrever. Fora da unidade, `_origens_da_celula` leria só `True`. Dentro dela, a admissão e o diagnóstico do lote leriam `True` e o valor da lavra comum. `_vinculo_da_lavra` passaria a aceitar o novo valor. O custo é alterar o contrato do JSON, conferir a passagem das origens para o efeito financeiro e tratar conservadoramente os `True` antigos, cuja proveniência é ambígua. `app/ponto/portas/celula.py:1184` · `app/ponto/portas/celula.py:1338` · `app/chamados/reconciliador.py:72` · `app/chamados/reconciliador.py:127` · `app/chamados/reconciliador.py:1824` · `app/chamados/reconciliador.py:1924`

### 4. Desfazer só o item 1

Perde-se o nexo `origem=<pk> esgotada` no próximo evento da mesma foto e o veto que impedia esse evento de produzir efeitos. A origem continua gravada com seu erro próprio, entra no contador de mortos e pode disparar o alarme. A publicação de frota mantém a retenção já coberta por teste. Essa redução abandona a exigência local da c84 e é compatível com o contrato escrito do O-OUTBOX. Frequência, pessoas afetadas e efeito no gravado em produção **[nao verificado]**. `app/ponto/portas/celula.py:1321` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824` · `app/chamados/management/commands/reconciliar_chamados.py:130` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:571` · `app/docs/CORTES.md:502`

### 5. Veredito

**LACUNA REAL** sobre dar à origem comum esgotada poder de veto sobre a mesma foto. A **O261, a 4a e o Teto Temporal** fixam quem decide, a ordem no caso da batida e quando o fato está apto. O **O-OUTBOX** fixa a gravação e a entrega do evento. O **E4B-RECALCULO-FORA-DA-TRAVA**, substituído pelo **PACOTE-0612-1205**, trata do recálculo da regeneração. O desenho da **FOLHA** fixa guarda de competência e horizonte. **MENOS E MAIS** orienta o escopo, e a **L-117** disciplina a decisão em aberto. Nenhum deles prescreve esse veto. `app/docs/PROMPTS.md:1184` · `app/docs/PROMPTS.md:1691` · `.claude/skills/ponto-e-escala/SKILL.md:12` · `app/docs/CORTES.md:502` · `app/docs/PROMPTS.md:3572` · `app/docs/PROMPTS.md:3574` · `app/docs/PROMPTS.md:3630` · `app/docs/BACKLOG.md:2589` · `app/docs/CORTES.md:628` · `app/docs/LEIS.md:138`

- **Visibilidade pela fila.** Desfazer o item 1 é a menor opção. O custo é perder o diagnóstico causal e a retenção específica da lavra comum. `app/ponto/portas/celula.py:1338` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824`
- **Visibilidade com retenção causal.** Distinguir as novas lavras comuns na chave existente preserva o veto no consumo e permite a reação síncrona fora dele. O custo é revisar os leitores do JSON e conviver com a ambiguidade dos eventos antigos. `app/ponto/portas/celula.py:1184` · `app/chamados/reconciliador.py:72` · `app/chamados/reconciliador.py:1824` · `app/chamados/reconciliador.py:1924`

Execução da suíte e comportamento das opções no ORM **[nao verificado]**. [nao verificado]

## 12/12 13:00 · sessao 9eb3a08aaada · - · - · origem=Ronald (tmux)

O corte **O261-E-F1-LAMPADA-COBRADO** fixa a sincronia no julgamento em que a batida acende o último marco da cobrança. Ele manda `lavrar → E2 → reconciliar`. O teste `F1EventoLampadaTest.test_RED_evento_marcos_acendem_e_o_chamado_fecha_sem_terminal_com_viva` cita esse corte e exige chamado terminal ao retornar de `registrar_batida`, sem pergunta viva numa escrita terminal. A asserção usa C6 para a vitalidade. O carimbo literal `celula_absolveu` imediatamente após a batida é coberto em outro teste, antes da validação. O corte foi estendido a `cobranca_indevida` com os marcos acesos no próprio julgamento. `app/docs/PROMPTS.md:1691` · `app/docs/PROMPTS.md:1696` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:434` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:486` · `app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:283`

A regra geral da O261 fixa a autoridade da célula e a precedência da sua assinatura dentro do reconciliador. O TETO TEMPORAL exige fato encerrado. Os respectivos testes chamam o reconciliador ou cada retratador separadamente da lavra. O teste do JUIZ-VARREDURA-3, sob 4a e O-OUTBOX, cobre expressamente o carimbo pelo consumidor e o C20 verifica o fecho após `_consumir()`. O corte geral do outbox manda que a transação grave o evento para o consumidor fora da pilha. Esses textos sustentam a exigência pontual acima, sem fixar sincronia para toda lavra comum nem a admissão de uma publicação pendente. `app/docs/CORTES.md:404` · `app/docs/CORTES.md:491` · `app/docs/CORTES.md:502` · `app/chamados/tests/test_o261_lavra_le_a_lampada.py:172` · `.claude/skills/ponto-e-escala/SKILL.md:12` · `app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:70` · `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:3` · `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:158` · `app/chamados/tests/test_c20_juiz3_outbox.py:286`

Para visibilidade, a menor mudança usa o vigia dos eventos mortos e restitui a condição anterior de `publicacao` na escrita. O contador atual já inclui qualquer evento sem baixa que esgotou as tentativas. A ampliação pode exibir a origem e o erro da própria linha morta. Como os despertares auxiliares também gravam `False`, interpretar todos os mortos da mesma foto como veto ampliaria a guarda. A perda do recuo é o diagnóstico causal no novo evento da mesma foto e a retenção dessa segunda entrega, ambos exigidos pelo RED da c84. `app/ponto/portas/celula.py:1172` · `app/ponto/portas/celula.py:1338` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824` · `app/chamados/management/commands/consumir_eventos_celula.py:74` · `app/ponto/tests/test_folha_online_defasagem.py:189`

A política da lavra comum c84 coincide com a da frota padrão para a mesma foto. Abrir a guarda usando `estrito=False`, `despachar=True` ou ausência de pedido financeiro alcançaria as duas. Admitir o conjunto como está também muda o efeito mensal, porque `_efeito_da_lavra` recebe todas as origens. O corte de recálculo da regeneração de `PROMPTS.md:3572` foi substituído expressamente em `:3574`. O sucessor trata da entrega financeira e da trava de empresa, sem decidir a retenção do fio da lavra comum. `app/ponto/portas/celula.py:1182` · `app/ponto/portas/celula.py:1318` · `app/ponto/portas/celula.py:1341` · `app/escala/models.py:1872` · `app/chamados/reconciliador.py:106` · `app/chamados/reconciliador.py:126` · `app/chamados/reconciliador.py:1934` · `app/docs/PROMPTS.md:3572` · `app/docs/PROMPTS.md:3574`

## 12/12 12:59 · sessao 8e95f492aa0f · - · - · origem=Ronald (tmux)

**Menor desenho com os dados atuais.** Restaurar `publicacao=frota is not None or em_unidade` em `app/ponto/portas/celula.py:1341`. A guarda e o efeito financeiro continuam lendo `True` em `app/chamados/reconciliador.py:72`, `:102`, `:106` e `:127`. A fila conserva o erro original de cada evento e o contador de mortos já lê todos os eventos esgotados, inclusive `False`. Se for preciso detalhar a saída, o comando existente pode mostrar ID, célula, dia e erro usando `filtro_evento_morto()`, com o rótulo **evento esgotado**. Isso dá visibilidade sem atribuir causalidade ao evento errado. `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1895` · `app/chamados/management/commands/consumir_eventos_celula.py:74` · `app/ponto/tests/test_o_outbox_celula.py:580`

**Limite dessa opção.** A origem da lavra comum deixa de bloquear a entrega por outro evento da mesma foto e de aparecer no erro do outro evento como `origem=N esgotada`. Isso é exatamente o que o selo alterado na c84 exige. O guardião do lote deve seguir discriminando `True`, pois remover o predicado incluiria também despertares esgotados que compartilham a identidade da foto e poderia bloquear indevidamente a entrega. `app/chamados/reconciliador.py:94` · `app/chamados/reconciliador.py:1820` · `app/ponto/tests/test_folha_online_defasagem.py:189` · `app/chamados/models.py:3897` · `app/ponto/nucleo.py:97`

**Colisão demonstrável do dado.** A frota e a unidade existem em memória no momento da escrita. Na c84 uma lavra comum e uma lavra em frota com opções padrão gravam o mesmo JSON para a mesma foto, inclusive `estrito=False`, `despachar=True` e `publicacao=True`. O hash é da foto, os relógios são do fato/da fila e não codificam o chamador. O `tipo='relavra'` com `origem_lavra` aparece apenas em pedido financeiro derivado e eventual. Aceitar todos os `True` fora da unidade libera a frota e pode alcançar a entrega financeira que exige unidade. `app/ponto/portas/celula.py:113` · `app/ponto/portas/celula.py:128` · `app/ponto/portas/celula.py:1152` · `app/ponto/portas/celula.py:1184` · `app/ponto/portas/celula.py:1225` · `app/ponto/portas/celula.py:1245` · `app/ponto/portas/celula.py:1332` · `app/escala/models.py:1872` · `app/chamados/reconciliador.py:106` · `app/chamados/reconciliador.py:127`

**Se a retenção causal da lavra comum for obrigatória.** Um terceiro valor explícito na chave existente `politica_lavra.publicacao` distinguiria, para eventos futuros, lavra comum, publicação de frota/unidade e despertar. A admissão leria `True`, a retenção da fila leria as duas classes de lavra e `_vinculo_da_lavra` validaria os valores aceitos. Isso altera o contrato da chave e exige decidir o tratamento de eventos legados ambíguos, que a cópia não permite reclassificar. Incidência em produção [nao verificado]. `app/ponto/portas/celula.py:1184` · `app/chamados/reconciliador.py:88` · `app/chamados/reconciliador.py:1824` · `app/chamados/reconciliador.py:1924`

O selo C20 declara 4a e O-OUTBOX, faz a lavra, confirma a foto e só então manda consumir antes de verificar o fechamento. A linha da c84 que exige o literal `True` cobre uma representação, enquanto a obrigação descrita no corte é salvar o evento junto ao veredito e consumi-lo de modo idempotente. `app/chamados/tests/test_c20_juiz3_outbox.py:1` · `app/chamados/tests/test_c20_juiz3_outbox.py:286` · `app/chamados/tests/test_c20_juiz3_outbox.py:301` · `app/chamados/tests/test_c20_juiz3_outbox.py:303` · `app/docs/CORTES.md:502`

## 12/12 12:59 · sessao 59b31ad438b7 · - · - · origem=Ronald (tmux)

A exigência específica de identificar a origem esgotada da lavra comum vem do item 1 do brief c84 e do RED que usa `salvar_e_emitir` diretamente. O RED exige que a origem conserve o erro original e que o novo evento da mesma foto fique pendente com o PK da origem no diagnóstico, sem fechar o chamado nem emitir pedido financeiro. O teste anterior da frota também verifica que a foto A retida deixa a foto B entregar sem débito. `app/ponto/tests/test_folha_online_defasagem.py:189-212` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:571-613`

Nenhuma lei escrita localizada exige essa atribuição por origem para a lavra comum ou sua admissão pela unidade. O **O-OUTBOX-CONTRATO-DE-ENTRADA** exige gravar o evento no mesmo `atomic` da lavra e prevê consumidor idempotente. A **L-060** exige vigia, a **L-061** manda ler a lâmpada e a **L-007** exige trilha dos atos críticos. O **DESENHO-FOLHA-E-DIA** trata de competência, horizonte e prova da frota. O **E4B-RECALCULO-FORA-DA-TRAVA** está expressamente substituído pelo **PACOTE-0612-1205**, que exige que o recálculo da regeneração nunca seja barrado em silêncio. O aval posterior libera a árvore que usa outbox para esse recálculo. `app/docs/CORTES.md:502` · `app/docs/LEIS.md:65` · `app/docs/LEIS.md:94-95` · `app/docs/PROMPTS.md:3572-3575` · `app/docs/PROMPTS.md:3591` · `app/docs/PROMPTS.md:3630`

A 4a diz que o evento carimba e julga na hora. O selo de ordem da batida cita a regra e verifica cartório antes do reconciliador. Nos selos de lastro que também citam a 4a, “no ato” inclui emitir evento pendente e conferir o fecho após o consumidor. O teste de retratação pela célula soberana cita o item 6c de Ronald, mas salva a lavra na fixture e chama o retratador separadamente. Esses testes fixam precedência, autoria e efeito, sem fixar os dois efeitos dentro do save comum. `.claude/skills/crons-e-tabuleiro/SKILL.md:11-15` · `app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:83-91` · `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:1-6` · `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:79-83` · `app/ponto/tests/test_lastro_parte3_fecho_na_pergunta.py:24-26` · `app/ponto/tests/test_lastro_parte3_fecho_na_pergunta.py:111-121` · `app/chamados/tests/test_selo_celula_absolve_o_chamado.py:1-5` · `app/chamados/tests/test_selo_celula_absolve_o_chamado.py:68-81`

O menor encaixe que mantém a reação síncrona e dá visibilidade é restaurar a expressão c82 baseada em `frota`/`em_unidade` e ler foto, identidade, ausência de baixa e teto no diagnóstico da fila, independentemente de `publicacao`. A admissão continua usando `True`. Aceitar qualquer evento vinculado como **retenção** também daria poder de veto a despertares que gravam `False`, inclusive recompute e abertura de chamado. Liberar `True` fora da unidade pega a frota de opções padrão e ainda pode chegar à entrega financeira que exige unidade. `app/ponto/portas/celula.py:1184-1192` · `app/ponto/portas/celula.py:1332-1341` · `app/chamados/reconciliador.py:88-141` · `app/chamados/reconciliador.py:1596-1605` · `app/chamados/reconciliador.py:1814-1829` · `app/ponto/nucleo.py:97` · `app/chamados/models.py:1047` · `app/ponto/portas/celula.py:1225-1249`

Desfazer só o item 1 conserva a emissão atômica, o erro próprio do evento morto, o contador e o alarme. A perda é o nexo da origem comum esgotada com o próximo evento da mesma foto e o bloqueio desse próximo evento pela origem. Isso abandona a exigência local da c84 e não fere as leis escritas localizadas. Frequência, colaboradores e efeito no gravado em produção [nao verificado]. `app/ponto/portas/celula.py:1321-1341` · `app/chamados/reconciliador.py:94-103` · `app/chamados/reconciliador.py:1596-1605` · `app/chamados/reconciliador.py:1814-1829` · `app/chamados/management/commands/reconciliar_chamados.py:129-147` · `app/docs/CORTES.md:502` · `app/docs/CORTES.md:628`

**Lacuna real** quanto a fazer da origem comum esgotada um veto à entrega da mesma foto, e quanto à exigência de que os efeitos síncronos sejam do mesmo `atomic` da lavra comum. Como encaixe técnico, preservar a reação da c82 com diagnóstico independente custa revisar o universo de eventos do diagnóstico e provar que despertares não ganham veto. Retirar o item 1 custa a perda do nexo e da retenção específica da c84. A regra de conduta diferencia encaixe técnico da escolha de comportamento. `CLAUDE.md:174-184` · `.claude/skills/paradas-e-avais/SKILL.md:40-46` · `app/chamados/reconciliador.py:94-116` · `app/chamados/reconciliador.py:1814-1829`

## 12/12 12:57 · sessao 417aeb6d5abb · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho | proximo: juntar a peça de produção, acertar o DSR por jornada e conferir suite e mutantes no Code | onde: app/ponto/tests/test_ramo2_heranca_vao.py:515

Gravei a peça p36 em nove arquivos de teste. Os asserts de P30 ainda reproduzem a perda da previsão de 20/11 no recorte estreito e o C9 indevido na folga. O teste de pausa batida com `False` ainda recebe zero de indenização. Suite com banco e certificação pelo Code e pelo opus ficam [nao verificado]. [P30](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_par_pelo_turno_p30.py:67) · [Pausa batida](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_intra_tolerancia.py:45) [nao verificado]

**DSR da herança.** Pela L-085, os dois pares de 240 min pertencem à mesma jornada. O previsto de 120 min é consumido uma vez. A HE é `240 + 240 − 120 = 360 min`, e o reflexo é `6 h ÷ 1 dia trabalhado × 1 repouso = 6 h`. A produção desconta o previsto por par e soma `(240 − 120) × 2 = 240 min`, dando as **4 h** reproduzidas nos dois subcasos. O defeito de cálculo está no motor, antes da soma do DSR. As **2 h** do teste também divergem da regra e corresponderiam a apenas 120 min de HE. Mantive a asserção original conforme a instrução para contas divergentes. [L-085](/home/ronald/wt-codex-par-pelo-turno-124324/app/docs/LEIS.md:117) · [Previsto por par](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:3231) · [Reflexo semanal](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:3014) · [Selo aberto](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_ramo2_heranca_vao.py:501) [nao verificado]

| Arquivo | Asserts e conta | Mutante que o selo cobre |
|---|---|---|
| [test_bateria_bo0611_05_ferias_desligado.py:165](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:165) | F1 e F1s usam `[('depois', 120)]` nas duas cascas com janela ligada. `19:00 − 17:00 = 120 min`, com 8 h pagas e zero HE50/HE100. F1s conserva o 403 antes de plantar as marcas. | Suprimir no espelho a ponta julgada pelo motor, ou aceitar F1s pela API. [Espelho](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/services/espelho.py:788) · [403](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:572) |
| [test_par_pelo_turno_p30.py:67](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_par_pelo_turno_p30.py:67) | `00:30–07:00 = 390 min` em **20/11** nos dois recortes. Na folga de 21/11, `07:00–00:00 = 1.020 min` fecha sem C9. O controle do dia previsto conserva o teto de `720 + 240 = 960 min`. | Filtrar a previsão a partir de `data_ini` perde a véspera. Usar os marcos gerais para o C9 da folga reaplica o teto de 960 min. Esses asserts dependem das duas correções da outra peça. [Motor](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:1002) · [Turnos](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/turnos.py:1543) |
| [test_par_pelo_turno_p1.py:394](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_par_pelo_turno_p1.py:394) | Declara 20/11 com célula sem bordas. `22:00–02:00 = 240 min` em 20/11 e `06:00–11:00 = 300 min` em 21/11, no juiz e na apuração. | Fazer `_vespera` usar o template apesar da célula sem bordas move os 300 min para 20/11. [Turnos](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/turnos.py:1275) |
| [test_col129_teto_vira_lista.py:209](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_col129_teto_vira_lista.py:209) | Os dois C9 exigem par fechado, `['ESTRUTURA']` e URL `None`. O vão é de 600 min e o teto é `240 + 240 = 480 min`. O caso novo acrescenta duas entradas sem saída, mantém a contagem par e exige `BATIDA` com URL de regularização. | Retirar o carimbo do par fechado derruba os C9. Retirar a decisão por batida solta devolve `ESTRUTURA` no caso novo. Retirar a rota `BATIDA` devolve URL `None`. [C9](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/turnos.py:1574) · [Dono](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/management/commands/e6_oraculo.py:104) · [Rota](/home/ronald/wt-codex-par-pelo-turno-124324/app/escala/services/cadastro_realidade.py:821) |
| [test_o280_bateria_da_lei.py:4841](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_o280_bateria_da_lei.py:4841) | B-P4c exige `18:30–18:30`, zero minutos e zero inversões. A releitura recebe `19:00–18:30` já publicado e exige 1 inversão, 0 relidos e os dois instantes no censo. | Retirar o limite pela saída no motor volta a entregar `19:00–18:30`. Retirar a guarda em `reler` produz 0 inversões e 1 relido. [Motor](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:1891) · [Releitura](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/calculador/periodo.py:701) | [nao verificado]
| [test_o10b_editar_dia_troca.py:170](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_o10b_editar_dia_troca.py:170) | G03 exige `(420 − 60) ÷ 52,5 = 6,857142857 h` de AN no `DiaPago` do dia assumido, com zero HE100 e zero folga trabalhada. Na folga de controle, `420 ÷ 52,5 = 8 h`. | Ignorar a pausa do DNA no cálculo do AN devolve 8 h no dia assumido. [Motor](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:1121) |
| [test_par_pelo_turno_p5.py:73](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_par_pelo_turno_p5.py:73) | Ambos os motores exigem `840 − 60 = 780 min` trabalhados, com zero HE e zero intra indenizada. O C9 conserva vão 840 e teto `540 + 240 = 780 min`. | Suprimir a pré-assinalação volta a 840 min trabalhados nos dois motores. O C9 depende do juiz de turnos, e os 780 trabalhados dependem do motor de INTERVALO. [Turnos](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/turnos.py:1567) · [Intervalo](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:2098) |
| [test_feriado_um_juiz.py:507](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_feriado_um_juiz.py:507) | R3 exige `(0, 7.5)` e `(DIA, 0, 7.5)`. A janela deixa zero pagável, e o teto desconta os 30 min reais do previsto: `(480 − 30) ÷ 60 = 7,5 h`. A prova de recusa sem dono continua no teste. | Tirar do teto os minutos reais bloqueados pela janela devolve 8 h. [Motor](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:1352) | [nao verificado]
| [test_intra_tolerancia.py:45](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_intra_tolerancia.py:45) | Com `False` e pausa batida, exige `(60, 15, 15)`. `60 − 45 = 15 min`, acima da tolerância de 10 min. | Condicionar a indenização da pausa batida a `indenizavel is True` devolve `(60, 15, 0)`. O assert depende da peça de INTERVALO. [Regra V2](/home/ronald/wt-codex-par-pelo-turno-124324/app/docs/BACKLOG.md:2863) · [Guarda atual](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:2114) |

## 12/12 12:54 · sessao a6f76d34c1bf · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Ronald decidir a admissão da lavra comum fora do outbox, Code conferir o RED da catraca | onde: chamados/reconciliador.py:106

Corrigi a família 4 na cópia. As famílias 1 a 3 ficam no mesmo ponto de decisão do item 1 da c84. O recorte em memória passou com **138 testes**. A suíte Django e o ORM ficam **[nao verificado]** porque `manage.py` parou no import de `django.core.management`. `chamados/reconciliador.py:1585` · `chamados/tests/test_os6_relogio_memoria.py:664` · `manage.py:11`

### Causas apuradas antes da edição

1. **Família 1 — item 1.** A lavra comum passou a gravar `publicacao=True`. O seletor passou a encontrar sua foto pendente, e a guarda exige uma unidade para qualquer publicação encontrada. Isso faz a pergunta pular o carimbo `celula_absolveu` e faz o chamado pular a retratação. No caminho que segue para as órfãs, a via mais fraca pode chegar primeiro. `ponto/portas/celula.py:1341` · `chamados/reconciliador.py:94` · `chamados/reconciliador.py:106` · `chamados/reconciliador.py:847` · `chamados/reconciliador.py:1296` · `chamados/reconciliador.py:2199`
2. **Família 2 — item 1.** A batida aprovada aciona o reconciliador sincronicamente e encontra a mesma guarda. O teste para em `(None, '')` no carimbo da batida, antes de chamar `validar_pergunta`. A perda de uma assinatura já gravada fica **[nao verificado]**. `ponto/signals.py:233` · `chamados/reconciliador.py:847` · `chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:283` · `chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:293`
3. **Família 3 — item 1.** Os quatro POSTs passam pelo mesmo reconciliador antes de emitir a disputa. Quando E2 carimba o último fio e C7 permite o fecho, a emissão seguinte pode abrir uma nova disputa e um novo chamado. Quando a admissão pula E2, a emissão reaproveita a disputa aberta, mas continua gerando perguntas por episódio. Isso explica a queda nas contagens de disputas e chamados com a contagem de perguntas preservada. O teste mede o estado ao fim dos quatro POSTs. A batida exata de cada fechamento em F1/F2 fica **[nao verificado]**. `ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:546` · `api/views.py:757` · `api/views_core.py:746` · `chamados/reconciliador.py:847` · `chamados/reconciliador.py:871` · `chamados/services/disputa_emissao.py:541` · `chamados/services/disputa_emissao.py:689`
4. **Família 4 — item 3.** A troca da consulta direta por `eventos_pendentes()` ocultou a raiz `EventoCelula` para a análise AST. A catraca passou a registrar `?eventos_pendentes`. Mantive o seletor comum e coloquei `select_for_update()` nele, sobre a consulta de `EventoCelula`. O consumidor pede a trava depois de identificar os eventos prontos. `chamados/tests/test_e1_v7_catracas.py:111` · `chamados/tests/test_e1_v7_catracas.py:390` · `chamados/reconciliador.py:1585` · `chamados/reconciliador.py:1796`

### Decisão pendente

Isolei o item 1 em memória com a porta e a guarda reais. Antes do item 1, a lavra comum era admitida fora da unidade e sua origem esgotada ficava invisível ao diagnóstico. Na c84, a mesma lavra é barrada fora da unidade e aparece no diagnóstico no teto. A publicação comum e uma publicação de frota com opções padrão gravam a mesma política para a mesma foto. Voltar a `False` perde a proteção no teto. Liberar publicações pendentes indistintamente alcança também a frota. `ponto/portas/celula.py:1184` · `ponto/portas/celula.py:1341` · `chamados/reconciliador.py:94` · `chamados/reconciliador.py:106` · `ponto/tests/test_folha_online_defasagem.py:189`

A **O261** dá precedência à célula no carimbo. O **O-OUTBOX-CONTRATO-DE-ENTRADA** exige a publicação atômica, e **E4B-RECALCULO-FORA-DA-TRAVA-0612-1200** manda a entrega financeira da regeneração pelo outbox. Esses cortes deixam em aberto se a lavra comum pendente pode produzir o efeito sincrônico enquanto a fila conserva a prova e o diagnóstico. Pela **L-117** e pelo corte **MENOS E MAIS** do brief, essa distinção pede decisão do Ronald. Mantive o item 1 como está. `docs/PROMPTS.md:1184` · `docs/CORTES.md:502` · `docs/PROMPTS.md:3572` · `docs/LEIS.md:138` · `chamados/reconciliador.py:106`

### RED da catraca

O mutante abaixo passou em `git apply --check` a partir da raiz do repositório. Em memória, a catraca voltou a apontar `?eventos_pendentes`, e o selo do relógio acusou a ausência da releitura com `travar=True`. Os dois labels para o Code são estes. `chamados/tests/test_e1_v7_catracas.py:390` · `chamados/tests/test_os6_relogio_memoria.py:664`

```text
chamados.tests.test_e1_v7_catracas.CatracaTravaTest.test_zero_trava_fora_de_trava_na_ordem
chamados.tests.test_os6_relogio_memoria.OutboxRelogioTest.test_RED_evento_chegado_na_primeira_consulta_entra_no_lote_com_seu_instante
```

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1582,14 +1582,10 @@ def consumidor_exclusivo():
     return _cm()
 
 
-def eventos_pendentes(*, using=None, travar=False):
+def eventos_pendentes(*, using=None):
     """Os eventos VIVOS na fila: nao processados e com tentativas sobrando."""
     from escala.models import EventoCelula
-    eventos = EventoCelula.objects
-    if using is not None:
-        eventos = eventos.using(using)
-    if travar:
-        eventos = eventos.select_for_update()
+    eventos = EventoCelula.objects if using is None else EventoCelula.objects.using(using)
     return eventos.filter(processado_em__isnull=True, tentativas__lt=MAX_TENTATIVAS_EVENTO)
 
 
@@ -1800,7 +1796,7 @@ def _consumir_unidade_celula(colab_id, selecionados, agora, out, using, lidos):
                 # O financeiro preserva a ordem de travas do mensal. A unidade de chamados só trava eventos prontos.
                 prontos = [e.pk for e in fila.exclude(pk__in=lidos - selecionados_ids)
                            if e.recalculado_em is not None or _pedido_financeiro(e) is None]
-                lote = list(eventos_pendentes(using=using, travar=True).filter(pk__in=prontos).order_by('pk'))
+                lote = list(fila.filter(pk__in=prontos).order_by('pk').select_for_update())
                 if not lote:
                     return False
                 ids_da_unidade = [e.pk for e in lote]
```

O seletor também atende à leitura inicial e ao diagnóstico do consumidor, aos comandos de consumo e reconciliação, e aos vigias de idade, absolvição, órfãs e lastro. Esses leitores usam o padrão `travar=False`. `chamados/reconciliador.py:1611` · `chamados/reconciliador.py:1623` · `chamados/reconciliador.py:1645` · `chamados/reconciliador.py:1693` · `chamados/reconciliador.py:1895` · `chamados/management/commands/consumir_eventos_celula.py:73` · `chamados/management/commands/reconciliar_chamados.py:70` · `ponto/services/lastro.py:471`

## 12/12 12:54 · sessao d61f094adb19 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir a suíte, os REDs e os mutantes, seguido do opus verificador | onde: app/ponto/tests/test_par_pelo_turno_p36.py:12

Os **6 testes novos e 6 controles passaram em memória**, com dublês de infraestrutura Django. Na base, os 6 testes novos falharam por asserção, em 11 casos contando os subtestes. Os 7 mutantes abaixo passaram em `git apply --check` na raiz da cópia e falharam nas asserções indicadas quando executados em memória. O diff tem os dois arquivos de produção e um arquivo de teste novo. Suíte completa, DIFF em sombra e efeito em folha real **[nao verificado]**. `app/ponto/turnos.py:1220` · `app/ponto/motor_calculo_v2.py:991` · `app/ponto/tests/test_par_pelo_turno_p36.py:12`

### Curas e REDs

| Cura | Cadastro, batidas e resultado medido |
|---|---|
| **1. Bordas do dia** | Cadastro **07:00–19:00**, com mapa que declara só **20/11**. Na folga de **21/11**, o par **07:00–00:00** permanece fechado com **1.020 min** e perde o C9 de **1.020 contra 960**. O par **00:00–08:00** conserva **480 min** e perde o aviso L-084. Com `None`, o pareador consulta as bordas gerais. A mesma consulta de bordas alimenta o fecho posicional. `app/ponto/tests/test_par_pelo_turno_p36.py:13` · `app/ponto/turnos.py:1220` · `app/ponto/turnos.py:1499` · `app/ponto/turnos.py:1542` |
| **2. Véspera prevista** | Cadastro **19:00–07:00** em **20/11**, sem célula. As batidas **00:30 E / 07:00 S** de **21/11** dão **390 min brutos em 20/11** nas duas consultas. Na base, a consulta iniciada em 21/11 atribuía os 390 min a 21/11. O mensal usa o dia julgado para aplicar o corte da competência, e o fechamento também consulta essa porta na virada de vínculo. `app/ponto/tests/test_par_pelo_turno_p36.py:27` · `app/ponto/motor_calculo_v2.py:1035` · `app/ponto/motor_calculo_v2.py:2839` · `app/ponto/services/fechamento.py:373` |
| **3. Entrada efetiva** | Cadastro **07:00–19:00**, janela com teto de **60 min**, batidas **05:00 / 06:00 / 06:30 / 19:00**. O primeiro fragmento termina às **06:00**, com **60 min fora da janela e zero efetivos**. O aviso passa de **60 para 120 min**. O ensaio fecha com **720 min trabalhados, zero de pausa descontada, 60 de intra indenizada e zero HE**. `_janela_do_par` lê o recorte. O espelho e Cadastro x Realidade leem o relato publicado. `app/ponto/tests/test_par_pelo_turno_p36.py:67` · `app/ponto/motor_calculo_v2.py:1916` · `app/ponto/motor_calculo_v2.py:2003` · `app/ponto/services/espelho.py:1302` · `app/escala/services/cadastro_realidade.py:446` |
| **4. Intervalo** | Com flag `False`, cadastro de **60 min** e batidas **07:00 / 11:00 / 11:45 / 19:00**, são **45 min de pausa, 15 suprimidos e 15 indenizados**, ante zero indenizado na base. O ensaio cobre 12x36, Comercial e Partido com e sem C9. Com apenas **07:00 / 19:00** e cadastro de **60 min por duração**, `False` dá **660 trabalhados, 60 descontados e zero indenizado**. `True` dá **720 trabalhados, zero descontado e 60 indenizados**. A duração declarada entra na conta sem atribuir horário à pausa. O calculador lê o desconto publicado, e o fechamento lê a rubrica de intra indenizada. `app/ponto/tests/test_par_pelo_turno_p36.py:93` · `app/ponto/tests/test_par_pelo_turno_p36.py:114` · `app/ponto/motor_calculo_v2.py:2128` · `app/ponto/calculador/periodo.py:746` · `app/ponto/services/fechamento.py:1254` |

### Chamadores com mapa

- **`_turnos_do_colab_puro`** recebia só o DNA histórico. Agora, para uma data sem célula, usa os marcos do vínculo escolhido por `vinculo_do_dia` quando `eh_dia_trabalho` confirma a previsão. A carga histórica fornece as folgas em lote. O ensaio conserva o C9 de **1.020 contra 960** e atribui os **390 min** noturnos à véspera prevista. `turnos_do_colab`, `dia_das_batidas` e a lista de teto leem esse histórico. `app/ponto/turnos.py:1959` · `app/ponto/turnos.py:2032` · `app/ponto/turnos.py:3145` · `app/ponto/turnos.py:3335` · `app/ponto/services/teto_na_lista.py:53` · `app/ponto/tests/test_par_pelo_turno_p36.py:39`
- **`turnos_via_autoridade`** também passava só DNA. Agora inclui os dias previstos do motor e, quando a lista de previsões está ausente, consulta o vínculo vigente para as datas candidatas. O ensaio confirma os mesmos valores de C9 e véspera nessa porta. A montagem de períodos, o vigia e o comando de corte leem seu resultado. `app/ponto/motor_calculo_v2.py:546` · `app/ponto/motor_calculo_v2.py:991` · `app/ponto/motor_calculo_v2.py:606` · `app/ponto/management/commands/vigiar_motor_autoridade.py:65` · `app/ponto/management/commands/aplicar_09_corte_b.py:143` · `app/ponto/tests/test_par_pelo_turno_p36.py:39`
- **`_turnos_do_juiz`** já alimentava os previstos do recorte. Agora inclui `data_ini - 1`. **`turnos_de_batidas`** repassa o mapa recebido. As chamadas de produção do propositor usam a porta sem mapa, com as bordas gerais. `app/ponto/motor_calculo_v2.py:1035` · `app/ponto/turnos.py:1580` · `app/ponto/turnos.py:1638` · `app/escala/services/propositor.py:117` · `app/escala/services/propositor.py:152` · `app/escala/services/propositor.py:522`

### Como os chamadores reconhecem pausa batida

A cópia tem **seis sítios de chamada em quatro métodos**. O gozo é medido à parte da existência da batida. `app/ponto/turnos.py:447` · `app/ponto/turnos.py:762` · `app/ponto/motor_calculo_v2.py:2128`

| Sítio | Evidência de pausa |
|---|---|
| 12x36, ramo sem intervalo no par | O publicador consulta o registro do dia julgado, preenchido pelo fecho posicional ou pelos pares marcados pelo pareador. `app/ponto/motor_calculo_v2.py:2134` · `app/ponto/motor_calculo_v2.py:2691` · `app/ponto/motor_calculo_v2.py:3213` |
| 12x36, ramo com intervalo no par | A lista de intervalos recebida antes do recorte prova a marcação. `app/ponto/motor_calculo_v2.py:3194` · `app/ponto/motor_calculo_v2.py:3218` |
| Partido, par único com C9 | `intervalos` e `vaos_sem_gozo` trazem os pares reconhecidos pelo juiz, inclusive abaixo do piso. O publicador também dispõe do registro do dia. `app/ponto/motor_calculo_v2.py:2697` · `app/ponto/motor_calculo_v2.py:3331` |
| Partido, entre períodos | As duas pontas pertencem ao mesmo turno e o par consta em `_pares_marcados`. `intervalos_do_turno` fornece os minutos de gozo. `app/ponto/motor_calculo_v2.py:3427` |
| Comercial, ramo sem intervalo no par | O publicador consulta o mesmo registro do dia julgado. `app/ponto/motor_calculo_v2.py:2134` · `app/ponto/motor_calculo_v2.py:3686` |
| Comercial, ramo com intervalo no par | A lista de intervalos anterior ao recorte prova a marcação. `app/ponto/motor_calculo_v2.py:3668` · `app/ponto/motor_calculo_v2.py:3690` |

### Mutantes

**M1 — devolver a borda geral para a chave ausente.** Morre `test_mapa_parcial_so_acusa_contra_bordas_do_dia_julgado`, com o C9 indevido no primeiro subteste e a L-084 indevida no segundo. `app/ponto/tests/test_par_pelo_turno_p36.py:13`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1220,3 +1220,3 @@
     def _bordas_do_dia(dia):
-        return _bm_all if marcos_por_dia is None else marcos_por_dia.get(dia, ())
+        return _bm_all if marcos_por_dia is None else marcos_por_dia.get(dia, _bm_all)
 
```

**M1 histórico e M1 motor — retirar a alimentação dos previstos em cada porta.** Cada mutante mata os dois subtestes da respectiva porta em `test_portas_com_vinculo_alimentam_c9_e_vespera_previstos_sem_celula`. O par de 1.020 min perde o C9 e o de 390 min cai em 21/11. `app/ponto/tests/test_par_pelo_turno_p36.py:39`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2032,7 +2032,2 @@
         _dono = _vinculo_do_dia(_cid, _d, escalas, celulas=_cel_por_chave)
-        tipo = getattr(_dono, 'tipo_escala', None)
-        marcos_do_dia = getattr(tipo, 'marcos_do_dia', None)
-        if (_d in candidatos and _d not in marcos and marcos_do_dia is not None
-                and _dono.eh_dia_trabalho(_d, celulas=_cel_por_chave, folgas=folgas) is True):
-            marcos[_d] = marcos_do_dia(_d)
         _dono_id = getattr(_dono, 'pk', None)
```

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -548,3 +548,3 @@
             _cid, min(_dias) - datetime.timedelta(days=1), max(_dias) + datetime.timedelta(days=1),
-            motor.escala, _vinculo, batidas,
+            None, _vinculo, batidas,
         )
```

**M2 — excluir a véspera do recorte de previsão.** Morre `test_vespera_prevista_sem_celula_entrega_390_min_nos_dois_recortes` na consulta iniciada em 21/11. `app/ponto/tests/test_par_pelo_turno_p36.py:27`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1034,3 +1034,3 @@
             fim = data_fim + datetime.timedelta(days=1)
-            vespera = data_ini - datetime.timedelta(days=1)
+            vespera = data_ini
             mpd = self._marcos_do_pareamento(
```

**M3 — publicar o aviso depois de limitar o recorte.** Morre `test_janela_recorta_60_min_e_avisa_120_min` porque o aviso volta a 60. `app/ponto/tests/test_par_pelo_turno_p36.py:90`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1922,2 +1922,5 @@
             return entrada, 0.0                             # dentro do piso: variacao normal de chegada
+        if saida is not None and marco > saida:
+            marco = saida
+            fora = (marco - entrada).total_seconds() / 60
         if _passou_teto:
@@ -1925,5 +1928,2 @@
                 j.dia, 'chegada fora da janela de HE', entrada, j.hi, fora)
-        if saida is not None and marco > saida:
-            marco = saida
-            fora = (marco - entrada).total_seconds() / 60
         return marco, fora
```

**M4 — condicionar também a pausa batida à flag.** Morrem os quatro subtestes de `test_pausa_batida_de_45_min_indeniza_15_com_flag_false`. A indenização cai de 15 para zero. `app/ponto/tests/test_par_pelo_turno_p36.py:93`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2134,3 +2134,4 @@
             pausa_batida |= dia in getattr(self, '_dias_com_pausa_batida', ())
-        indenizavel = pausa_batida
+        indenizavel = (pausa_batida and self._escala_do_calculo is not None
+                       and self._escala_do_calculo.intervalo_indenizavel)
         if not pausa_batida and self._escala_do_calculo is not None:
```

**M4 duração — retirar o desconto da pausa cadastrada só em minutos.** Morre `test_pausa_cadastrada_so_por_duracao_desconta_60_sem_batida` com `False`, que volta a 720 trabalhados e zero descontado. `app/ponto/tests/test_par_pelo_turno_p36.py:114`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2141,12 +2141,2 @@
                 desconto_base = self._intra_real(self._intervalos_na_janela(entrada, saida_base, pausas))
-                if devido is not None and not pausas:
-                    from ponto.juiz_batida import intervalo_cadastrado
-
-                    minutos, fonte = intervalo_cadastrado(
-                        self._escala_do_calculo, dia, vinculo=getattr(self, '_ec', None),
-                        celulas=self.celulas_alimentadas)
-                    if fonte == 'duracao declarada':
-                        # O cadastro informa minutos, sem localizar a pausa no relógio.
-                        desconto = min(minutos, max(0, (saida - entrada).total_seconds() / 60))
-                        desconto_base = min(desconto, max(0, (saida_base - entrada).total_seconds() / 60))
                 gozado = desconto if fim_do_gozo == saida else desconto_base
```

Os gabaritos antigos da peça de testes ainda esperam C9 com mapa que só declara o dia seguinte, 21/11 no recorte estreito, desconto zero para pausa cadastrada só por duração e indenização zero para 45 min batidos com `False`. Esses testes existentes ficaram intactos. `app/ponto/tests/test_par_pelo_turno_p17.py:26` · `app/ponto/tests/test_par_pelo_turno_p30.py:37` · `app/ponto/tests/test_par_pelo_turno_p30.py:73` · `app/ponto/tests/test_intra_tolerancia.py:45`

## 12/12 12:53 · sessao f088697251f5 · CRON-MORTO-APARECE-1212-1226 · verificador · origem=Code

RESUMO: verde | proximo: abrir o construtor apos o pouso da CRON-NAO-CABE-SOMBRA-87-MIN | onde: x_brief.md:1 [nao verificado]

**1. A correção fecha a divergência do laudo anterior.** Conferi os quatro nomes na cópia com `todas_as_entradas()` e `nome_do_cron()`. A consulta percorre `CRONS` e `ENCADEADOS` sem pedir o horário. O envelope recebe nome e empresa nos dois primeiros argumentos e grava `${N}_${E}.flag`. `x_laudo_v1.md:7-11`, `app/config/crons.py:1853-1864,2359-2361`, `bin/cron_run.sh:5,29-35`

| Declaração | Chave da flag no recorte | Evidência |
|---|---|---|
| `ENC('lavrar_retrato_folha', ...)` | `lavrar_retrato_folha_-.flag` | `app/config/crons.py:1687-1689,1916-1917`, `bin/encadeado.sh:71,101-104`, `x_vivo.md:32` |
| `C(..., 'pipeline_placar', ...)` | `pipeline_placar_-.flag` | `app/config/crons.py:29-33,747,1543-1546,1936-1945`, `x_vivo.md:34` |
| `RAW(..., '... noturno.py', ...)` | `noturno.py_-.flag` | `app/config/crons.py:594-595,1539-1546,1932-1935`, `x_vivo.md:33` |

**2. O rótulo e a separação cumprem o aval.** `flag desde` identifica o `mtime` da flag. O envelope faz `touch` após a abertura bem-sucedida da pauta e preserva a flag nas falhas seguintes. No recorte de 12/12, o resultado esperado é `N=3` e três avisos de produção, pois as três flags declaradas passam de 24 h. `_echo_teste` fica visível no ESTADO como `flag sem cron declarado: _echo_teste`, fora de `N` e do `PAREI` pela regra geral de declaração. O topo usa a trava e a troca atômica existentes e insere o aviso abaixo da janela do Stop. `x_aval.txt:1`, `x_brief.md:8-11`, `x_vivo.md:29-34`, `bin/cron_run.sh:29-35`, `bin/disco_estado.py:413-446`, `app/core/esteira_vigia.py:850-866,919-937`

**3. Nenhuma frase precisa ser trocada.** O brief exige que o selo prove que a mesma flag do elo chega ao ESTADO e, passadas 24 h, ao topo do RELATO. A abertura do construtor segue condicionada ao pouso indicado na primeira linha do brief. `x_brief.md:1,8-14`, `x_vivo.md:10,28` [nao verificado]

O pouso posterior ao recorte, o início das falhas do `noturno.py` em 23/10 e a gravação efetiva da pauta em produção ficam [nao verificado]. `x_vivo.md:10,28,52-59`, `x_brief.md:5`, `bin/cron_run.sh:32-35`

## 12/12 12:51 · sessao 375ad6cc94b3 · CRON-MORTO-APARECE-1212-1226 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o universo do ESTADO e do PAREI no brief | onde: x_brief.md:8

**1. Os dois itens e o Pronto.** Confirmei as duas correções da premissa. `lavrar_retrato_folha` está declarado como `ENC`, e os 16 elos da corrente passam por `cron_run.sh` quando executam. As duas chamadas estão em `bin/encadeado.sh:101-104` nesta cópia. O recorte mostra RC 1 de 06/12 a 12/12 e a flag do retrato com `mtime` de 06/12 às 07:08. Os bytes do `encadeado.sh` executado em produção e a pauta efetivamente gravada no banco ficam [nao verificado]. `app/config/crons.py:1564-1847,1875-1918`, `app/docs/RELATO.md:3449`, `x_vivo.md:29-43`

O item (1) cabe como selo de regressão. O corte do VIGIA está em `bin/cron_run.sh:27-28`, e o bloco que abre e fecha está em `:29-36`. A linha `:24` citada no aval cria o diretório dos carimbos. RC 1 deixa placar e, se a abertura da pauta retorna sucesso, cria a flag. Nova falha preserva a flag. RC 0 ou 2 carimba o fim e remove a flag da mesma chave após a recuperação bem-sucedida. O **RED do Pronto** deve exigir que a mesma flag do elo apareça no ESTADO e, depois de 24 h, no topo. O retrato segue visível enquanto a flag existir. A recuperação após o pouso da RETRATO-CAI-NO-LINK fica [nao verificado]. `x_aval.txt:1`, `x_brief.md:9-11`, `bin/cron_run.sh:11-38`, `bin/gerar_estado.py:355-365`

**2. A divergência que sobra.** O recorte distingue **três crons quebrados e um resíduo de selo**. Pela redação atual, as quatro flags entram no leitor e todas passam de 24 h. Isso admite `N=4` e um `PAREI` de produção para `_echo_teste`. A LEI-AKITA 8 exige que o rótulo diga o que se conta e que o contador corresponda ao universo. A LEI-AKITA 1 põe a cura do resíduo na origem. `app/docs/RELATO.md:3449`, `x_vivo.md:29-34`, `x_brief.md:5,8-10`, `CLAUDE.md:11-13,29-30`

Em `x_brief.md:8`, troque **“Ele LE; nao julga exit nem recalcula pelo placar.jsonl.”** por:

> O ESTADO e o RELATO usam a mesma leitura das flags de crons de produção. O resíduo de selo identificado na sonda, `_echo_teste_-.flag`, fica fora de `N` e do `PAREI` de produção. A limpeza do resíduo na origem cabe à SELOS-GRAVAM-NA-RAIZ. O leitor usa a flag e seu `mtime`, sem julgar exit nem consultar o placar.

**3. Proibidos.** O contrato exclui horário e grade, alarme por push e juiz novo. O módulo proposto é leitor. A decisão de morte e recuperação continua no envelope. As 24 h definem a publicação de uma quebra já registrada, conforme o aval. O `--contar` do placar continua medindo a última corrida numa janela de 26 h. `x_aval.txt:1`, `x_brief.md:8-14`, `bin/cron_run.sh:29-36`, `app/docs/LEIS.md:60`, `app/core/services/crons_quebrados.py:17-48`, `bin/placar_code.sh:477-481`

**4. Topo do RELATO.** A forma `PAREI: PRODUCAO -- CRON-VIGIA …` satisfaz o aviso pedido. Conferi em memória com o topo fornecido e com um caso contendo `lei:` e `PAREI: !`. Inserida após a segunda linha útil, a linha fica no bloco do topo, preserva a faixa e a janela do Stop e mantém as outras travas. A substituição e a remoção devem usar o marcador próprio `CRON-VIGIA` pela operação do Disco, sob a mesma trava e troca atômica. O aviso sem `!` passa sem estacionar obra ou devolver turno. O selo completo e os mutantes ficam [nao verificado]. `x_aval.txt:1`, `x_brief.md:10,19,23`, `CLAUDE.md:178-179`, `bin/hook_stop_fila1.py:518-569,1757-1802`, `bin/disco_estado.py:413-446`, `app/core/esteira_vigia.py:850-866,919-937`

## 12/12 12:47 · sessao cfa5e2fe4cbf · CRON-NAO-CABE-SOMBRA-87-MIN · verificador · origem=Code

RESUMO: achado | bloqueia 2 | proximo: corrigir a classificação das corridas e os horários obsoletos fora da grade | onde: bin/crons_duracao.py:96

## 1. Bloqueios e estado das correções

A mensagem termina no meio de `x_diff_obra.patch`. O delta c18→c19, o laudo da c18, o laudo B1–B4 da c16 e a entrega citada não aparecem no material recebido. A correspondência entre os itens daqueles laudos e os achados abaixo, inclusive o estado individual de **B1, B2, B3 e B4**, fica **[nao verificado]**. A identidade Git da cópia e a instalação no host também ficam **[nao verificado]**.

| Ponto conferido na cópia | Estado e evidência |
|---|---|
| Sombra cabe com a medida versionada | **Fechado na grade fixa.** `00:13 + 11.986 s = 03:32:46`. Com arredondamento e dois minutos de tolerância, a reserva termina às **03:35**, 25 minutos antes do backup das 04:00. A falta de medida e o estouro continuam levantando exceção. `app/config/crons.py:240–241,284–305,386`; `app/config/crons_duracao.json:92`. |
| Cartório por empresa, virada de hora e prazo do primeiro elo | **Fechado para a grade atual.** Empresas 2, 3 e 4 disparam às 06:27, 07:10 e 07:22 e terminam, no orçamento, às 07:08:48, 07:21:18 e 07:23:27. O primeiro elo espera os três carimbos até **07:28:27**. Render e medidor usam o mesmo cálculo de deslocamento. `app/config/crons.py:672,1606–1634,2028,2464–2473`; `app/config/crons_duracao.json:65–67`; `app/config/orcamento_cron.py:40–50`; `bin/encadeado.sh:88–99`. |
| Durações que faltavam na cauda da corrente | **Fechado na cópia.** `lavrar_cxr_do_motor` tem 1.053 s e `selo_leitores_no_mesmo_numero` tem 934 s. A ausência de chave específica e global levanta `ValueError`. `app/config/crons_duracao.json:39,88`; `app/config/orcamento_cron.py:17–29`. |
| Domingo, segundas e leitura do fio pelo placar | **Fechado no orçamento.** Domingo, `vigiar_motor_autoridade` termina às **08:39:27** e o placar começa às **08:40**. Segunda, `detectar_vinculo_divergente` fica às **07:36**, `vigiar_familia_ausencia` às **08:42** e `vigiar_familia_escala` às **09:06**. O carimbo do fio fica orçado para **08:38:33**. `app/config/crons.py:644,647,791,796,802–804`; `app/config/crons_duracao.json:23,118–121`. |
| Entradas que só estavam no host e instalação pela grade | **Fechado no render.** As duas entradas ACORDA estão declaradas e passam pelo envelope. `check` e `install` chamam o mesmo `render`. O teste exige uma ocorrência de cada entrada. `app/config/crons.py:342–348`; `app/chamados/tests/test_contract_crons.py:118–136`; `bin/crons.sh:18–30`. |
| Medição pelo horário instalado, por empresa e por resultado | **Parcial.** A seleção usa o crontab instalado, separa empresas e preserva o JSON se a leitura do crontab falhar. A classificação por código de saída ainda confunde execução completa com falha. `bin/crons_duracao.py:43–66,92–122`; `bin/tests/test_medicao_de_cron_nao_expira.sh:118–161,198–203`. |
| Consulta única de horários | **Parcial.** As duas horas finais estão no código e na consulta. O teste da consulta ignora a linha que começa com `domingos`, e o comentário operacional do deploy ainda apresenta 03:30 como hora vigente e como motivo da isenção do portão. `app/docs/CRONS.md:98–99`; `app/core/tests/test_crons_na_documentacao.py:64–85`; `bin/deploy.sh:224–239`; `app/config/crons.py:360`. |

**BLOQUEIO 1 — o filtro novo reduz “corrida inteira” a dois códigos.** Um `crons.sh check` que termina a comparação e encontra divergência sai com `1` e perde a amostra. Um `crons.sh check` cujo render falha sai com `2` e **entra** na medida se passar pelos demais filtros. Assim, uma falha rápida pode substituir a medida anterior pelo piso. São dois efeitos da mesma classificação. `bin/crons.sh:18–23`; `bin/crons_duracao.py:31–36,92–118`.

**BLOQUEIO 2 — o novo horário do reload deixou uma instrução operacional falsa.** A grade passou a dispará-lo às 04:16, após o backup e após o fim orçado da sombra. `deploy.sh` ainda diz que o horário vigente é 03:30, antes do dump, e apresenta a indisponibilidade do carimbo como razão da isenção. A isenção continua implementada no ramo `AGENDADO`. `app/config/crons.py:235–241,356–361`; `bin/deploy.sh:132–145,224–239`.

**FILA — defeitos já presentes nas rotas de saída e nos leitores.** `sombra.sh --bloco` pode gravar `SOMBRA_STATUS=FALHOU` e terminar com `0` pelo `echo` final. O medidor também aceita o horário de uma execução semanal em outro dia, pois o comparador lê só hora e minuto. E o placar procura dependência na empresa do dependente ou em `-`: para um dependente global de `processar_cartorio`, isso deixa de fora os três registros `2/3/4`. `bin/sombra.sh:526–539,583`; `app/config/crons.py:2464–2480,672`; `app/core/management/commands/pipeline_placar.py:75–83,128–134`.

## 2. Sobreposições e dependências declaradas

**No recorte B6 da grade fixa, o resultado é zero pares em dia comum, zero no domingo e zero na segunda.** Recalculei com os segundos do JSON, cada disparo por empresa, as duas horas de `gerar_alertas`, RAW e a interseção dos dias da semana. Também deu **zero dependências declaradas com início anterior ao fim orçado** dos respectivos pré-requisitos, incluindo os elos que têm consumidores fixos. Exemplos de borda: `reconciliar_grade` termina às **06:23:44**, antes de `detectar_cluster_espurio` às **06:24** e `detectar_par_relampago` às **06:26**. `esmeril_espelho` termina às **09:04:33**, antes de `pautas_do_esmeril` às **09:05**. `app/config/orcamento_cron.py:17–24,67–112`; `app/config/crons.py:504,648,657,695–700`; `app/config/crons_duracao.json:28,82`.

O resultado B6 cobre a grade de horas fixas. Há concorrência orçada com os recorrentes e com os elos por carimbo. Por exemplo, `acorda.py` e `consumir_eventos_celula` disparam juntos a cada minuto, e ambos disparam durante a sombra. Para a corrente, estes são os cruzamentos com a grade fixa, usando o cenário serial de prazos da própria árvore. `app/config/crons.py:346–348,386,430,2039–2040`; `app/config/orcamento_cron.py:40–50,67–81`.

| Dia | Pares entre a corrente e a grade fixa no cenário orçado |
|---|---|
| Todos | `apurar_furos_diarios` × `reconciliar_vinculo`; `disparar_perguntas_competencia` × `detectar_intervalo_ausente` e `supra_juiz --executar/2`; `reconciliar_perguntas_orfas` e `lavrar_deslogados` × esse mesmo `supra_juiz`. `lavrar_he_pendente` cruza **todos os disparos fixos entre o `supra_juiz --executar/2` ainda em execução e `negou_fogo_diario.sh` às 08:27**, inclusive. `app/docs/CRONS.md:75–92,118–135`; `app/config/crons_duracao.json:10,24,40,44,83,95`. |
| Todos, continuação | `recusar_ponta_pequena` × `negou_fogo_diario.sh`, `lavrar_teto_do_dia` e `lavrar_jornada_lixo`; `vigiar_txt_dominio` × `lavrar_jornada_lixo`; `lavrar_retrato_folha` × `lavrar_previsto_cego` e `lavrar_furo_sem_canal`; `vigiar_pausa_export` e `vigiar_retido_calado` × `lavrar_furo_sem_canal`; `vigiar_fio_morto` × `censo_fase_12x36`; `vigiar_ausencia_x_veredito` e `vigia_pareador_celula` × `pipeline_placar`. `app/docs/CRONS.md:91–99`; `app/config/crons_duracao.json:43,49–51,85,114–124`. |
| Todos, cauda | `lavrar_cxr_do_motor` × todos os disparos fixos de **08:41 a 08:52**; `selo_leitores_no_mesmo_numero` × `esmeril_espelho` e `pautas_do_esmeril`. `app/docs/CRONS.md:100–111`; `app/config/crons_duracao.json:28,39,88`. |
| Domingo, adicionais | `vigiar_motor_autoridade` × `vigiar_fio_morto` e `vigiar_carimbo_sem_registro`. `app/config/crons.py:644,1857,1895`; `app/config/crons_duracao.json:117,120–121`. |
| Segunda, adicionais | `detectar_vinculo_divergente` × `lavrar_he_pendente`; `vigiar_familia_ausencia` × `lavrar_cxr_do_motor`; `vigiar_familia_escala` × `selo_leitores_no_mesmo_numero`. `app/docs/CRONS.md:77,101,112`; `app/config/crons_duracao.json:39,44,88`. |

## 3. O que entra na medida

- **Corrida boa que sai.** Um `check` que entregou um diff válido sai com `1`. Também sai uma corrida bem-sucedida em horário que já foi substituído no crontab, por exemplo cartório da empresa 3 às 06:29 depois da troca para 07:10. Um registro sem `exit` também é descartado, mesmo que a execução subjacente tenha sido boa. `bin/crons.sh:21–23`; `bin/crons_duracao.py:43–66,92–100`; `bin/tests/test_medicao_de_cron_nao_expira.sh:118–151`.
- **Corrida ruim que fica.** O render que falha com `2` passa pelo filtro de saída. O bloco da sombra que termina com `0` após gravar `FALHOU` também passa. O envelope grava segundos e código de saída, sem o estado do `.sombra_stamp` ou a causa do `2`. `bin/crons.sh:18`; `bin/sombra.sh:526–539`; `bin/cron_run.sh:11–13`; `bin/crons_duracao.py:94–101`.
- **Só houve falhas rejeitadas na janela.** Sem amostra aceita, a chave antiga fica com o mesmo valor. Sem chave antiga, nenhuma chave nova nasce. Na leitura, um disparo por empresa pode usar a chave global e, se ambas faltarem, o orçamento levanta `ValueError`. O JSON recebe `gerado_em` novo mesmo ao preservar a medida antiga. Quais desses casos ocorreram no host **[nao verificado]**. `bin/crons_duracao.py:100–124`; `app/config/orcamento_cron.py:17–29`.

## 4. Quem lê o carimbo do fio morto

A conta sai de **07:22 + 87 s + 5 min = 07:28:27**. Somando os dez elos anteriores, inclusive os 30 s de `vigiar_retido_calado` na ordem serial, sai **08:32:18** para o início orçado de `vigiar_fio_morto`. Com mais 375 s, o fim é **08:38:33**. Isso dá **87 s de folga** até o placar. Os prazos do shell valem para esperar carimbos. O comando iniciado pode ultrapassar sua duração orçada. `app/config/orcamento_cron.py:7–8,40–50`; `app/config/crons.py:1794–1803,1857`; `app/config/crons_duracao.json:10,24,40,44,50,67,83,85,120,122–124`; `bin/encadeado.sh:88–107`.

- **`pipeline_placar --alarme`, às 08:40**, lê `fio_morto.json` para `fio_mudo_alvos` e `nunca_bateu_sem_adesao`. Carimbo velho, ausente, ilegível ou sem os campos esperados resulta em `FIO_MUDO NAO_MEDIDO`. `app/config/crons.py:804`; `app/core/management/commands/pipeline_placar.py:87–109,137–138,149–163`.
- **`ESTADO.md`**, via `relato.sh` → `gerar_estado.py` → `fio_estado.ler`, consulta o mesmo JSON na próxima passagem do timer de cinco minutos. A fase desse timer e a hora efetiva da leitura no host ficam **[nao verificado]**. A consulta avulsa de `fio_estado.py` também lê o JSON. `bin/hasner-relato.timer:4–8`; `bin/relato.sh:53`; `bin/gerar_estado.py:255–263`; `bin/fio_estado.py:53–65,98–114`.
- **`vigiar_carimbo_sem_registro`** espera o **arquivo de conclusão** do fio, com prazo orçado de **08:38:33**. O JSON de censo é gravado na corrida de frota antes do possível `exit 2`, e o envelope escreve o arquivo de conclusão depois da saída. `app/config/crons.py:1895–1897`; `bin/encadeado.sh:88–105`; `app/chamados/management/commands/vigiar_fio_morto.py:268–313`; `bin/cron_run.sh:19–25`.

## 5. Efeito para quem lê a saída

Os horários de **antes** abaixo são os do lado removido do diff da obra. Os de **depois** são os da cópia. Onde houve apenas mudança de hora, a coluna descreve a gravação ou saída que passa a ocorrer no novo disparo. Entregas efetivas, volume, pessoas atingidas e horários reais no host **[nao verificado]**.

| Cron | Antes → depois | Quem percebe e o que sai |
|---|---|---|
| `gerar_alertas` | 08:00/18:00 → **08:47/18:47** | O painel de Inteligência lê os `AlertaInteligencia` não lidos. Grava um alerta novo por tipo e colaborador no dia, ou por tipo nos alertas globais. Alerta crítico novo tenta push ao DP. `app/config/crons.py:799–801`; `app/inteligencia/management/commands/gerar_alertas.py:13–40`; `app/inteligencia/views.py:132–133`. |
| `alertar_disputas_pendentes` | 08:00 → **08:50** | O colaborador recebe tentativa de push para Meu Atendimento e a supervisão recebe o agregado por empresa. Grava `ultimo_alerta_diario`, trilha `push_disp_diario` e `disputa_velha` para pendências com mais de sete dias. O carimbo do colaborador precede o push. `app/config/crons.py:800`; `app/ponto/management/commands/alertar_disputas_pendentes.py:42–115`. |
| `detectar_par_relampago` | 06:26 → **06:26**, `--dias 2 --apply` | Controle pedido. O admin lê o C13 em Cadastro x Realidade. O cron grava o sinal de par relâmpago ou embutido em `MetricaSnapshot`, com as batidas do par para revisão humana. `app/config/crons.py:657`; `app/ponto/management/commands/detectar_par_relampago.py:244–278`; `app/ponto/services/par_relampago_na_lista.py:117–165`; `app/escala/services/cadastro_realidade.py:411–428`. |
| `processar_cartorio --apply` | 06:27/06:29/06:31 → **06:27/07:10/07:22** | Empresas 3 e 4 têm a varredura mais tarde. Colaborador, supervisão e leitores da célula podem ver depois a ata, o veredito, o chamado ou a pergunta produzidos pelo lote. Os caminhos por evento também chamam o juiz. `app/config/crons.py:672`; `app/ponto/management/commands/processar_cartorio.py:41–69`; `app/ponto/services/cartorio.py:10–14,1159–1171,2154–2183`. |
| `supra_juiz --executar` | 06:54/06:56/06:58 → **07:31/07:34/07:35** | Quem acompanha chamados vê mais tarde as retratações efetivas de cobranças indevidas. A porta protege chamados com conversa e registra os resultados no log. `app/config/crons.py:649`; `app/docs/CRONS.md:118–127`. |
| `supra_juiz --encerrada --alarme` e `supra_juiz --alarme` | 07:25/07:27/07:29 → **08:11/08:14/08:15** e 07:33/07:35/07:37 → **08:20/08:23/08:24** | Operação lê os dois alarmes A6, da competência anterior e da corrente. Saída em log e `exit 2` por divergência. `app/config/crons.py:652–656`; `app/docs/CRONS.md:128–135`. |
| `flip_automatico --competencia --apply` | 07:12 → **07:49** | Admin e DP veem o tipo da batida corrigido, trilha `flip_auto` e ocorrência nos chamados do dia. Quando há correções, o DP recebe push. `app/config/crons.py:757`; `app/ponto/management/commands/flip_automatico.py:64–91`. |
| `marcar_foto_ausente_retro --apply` | 07:26 → **08:25** | Nasce ou se atualiza a disputa `foto_ausente` que chega à fila, com referência à batida e origem `cron_foto_ausente`. Às 08:50, o alerta de disputas já pode encontrar uma disputa que a varredura das 08:25 abriu. `app/config/crons.py:734,800`; `app/ponto/management/commands/marcar_foto_ausente_retro.py:63–77,94–107`; `app/ponto/management/commands/alertar_disputas_pendentes.py:30–35`. |
| `escalonar_documentos_ausencia --apply` | 07:51 → **08:41** | Colaborador recebe cobrança D0/D+2/D+7. No vencimento, DP recebe a pauta de decisão e a ausência passa a `aguardando_decisao`. `app/config/crons.py:766–767`; `app/ponto/management/commands/escalonar_documentos_ausencia.py:1–7,24–29`; `app/ponto/services/ausencia.py:1153–1235`. |
| `alertar_justificativas_sla`, `alertar_retornos`, `alertar_ferias_vencendo` | 07:45 → **08:44**; 07:46 → **08:45**; 07:47 → **08:46** | DP recebe, respectivamente, push de justificativas vencidas, retornos e férias vencendo. O de férias também envia push ao colaborador elegível. Os comandos registram a saída da rodada nos logs da grade. `app/config/crons.py:659–660,759`; `app/ponto/management/commands/alertar_justificativas_sla.py:30–38`; `app/ferias/management/commands/alertar_retornos.py:39–47`; `app/ferias/management/commands/alertar_ferias_vencendo.py:50–87`. |
| `pautas_de_ferias`, `vigiar_familia_ausencia`, `vigiar_familia_escala` | 07:49 → **08:48**; segunda 07:53 → **08:42**; segunda 07:55 → **09:06** | Pautas de férias por competência e pauta semanal de ausência vão ao DP. A pauta semanal de escala vai à supervisão. Os vigias semanais escrevem quando há contador aceso e dão baixa quando zera. `app/config/crons.py:762,791,796`; `app/ferias/management/commands/pautas_de_ferias.py:145–171`; `app/ponto/management/commands/vigiar_familia_ausencia.py:1–7,20–27`; `app/ponto/management/commands/vigiar_familia_escala.py:1–7,26–35`. |
| `pre_fechamento --apply` | 05:25 → **05:35** | DP vê a pauta de bloqueios para fechar, por competência. `app/config/crons.py:448`; `app/folha/management/commands/pre_fechamento.py:41–67,85–110`. |
| `detectar_vinculo_divergente --lavrar` | segunda 06:52 → **07:36** | Admin e geofence passam a ler mais tarde a fotografia C8 gravada em `MetricaSnapshot`. `app/config/crons.py:647`; `app/ponto/management/commands/detectar_vinculo_divergente.py:23–30,43–54`; `app/escala/services/cadastro_realidade.py:395–400`; `app/ponto/services/geofence.py:71–76`. |
| `lavrar_teto_do_dia`, `lavrar_previsto_cego`, `censo_fase_12x36` | 07:42 → **08:28**; 07:33 → **08:30**; 07:38 → **08:33** | Admin em Cadastro x Realidade recebe mais tarde as lavras do teto do dia, previsto cego e desvio de fase 12x36. São snapshots. A pauta semanal de escala lê a lavra de fase. `app/config/crons.py:555–563,693–694`; `app/ponto/services/teto_na_lista.py:110–122`; `app/escala/services/previsto_cego.py:50–54`; `app/escala/services/fase_12x36.py:85–99`; `app/ponto/management/commands/vigiar_familia_escala.py:1–7`. |
| `lavrar_fase_conflitante`, `lavrar_vigencia_sem_trilha`, `lavrar_vigencia_impossivel`, `lavrar_jornada_lixo`, `lavrar_furo_sem_canal` | 07:14 → **07:53**; 07:16 → **07:55**; 07:17 → **08:16**; 07:31 → **08:29**; 07:36 → **08:31** | Leitores dos contadores de saúde e auditoria recebem as novas fotos nesses horários. Os cinco gravam `MetricaSnapshot`. `app/config/crons.py:535–546,564–580`; `app/escala/management/commands/lavrar_fase_conflitante.py:29–41`; `app/escala/management/commands/lavrar_vigencia_sem_trilha.py:27–38`; `app/escala/management/commands/lavrar_vigencia_impossivel.py:33–44`; `app/inteligencia/management/commands/lavrar_jornada_lixo.py:59–69`; `app/chamados/management/commands/lavrar_furo_sem_canal.py:43–57`. |
| `esmeril_espelho --apply` e `pautas_do_esmeril` | 08:30 → **08:52**; 08:40 → **09:05** | Placar, copiloto e leitores da lavra recebem mais tarde a foto de anomalias do Esmeril. `pautas_do_esmeril` roda em **dry-run** na grade e imprime quantas pautas da supervisão abriria, fecharia ou manteria. `app/config/crons.py:695–699`; `app/ponto/services/esmeril_espelho.py:1–7,323–360`; `app/ponto/management/commands/pautas_do_esmeril.py:10–22`. |
| `calcular_metricas` e `calcular_scores` | 03:20 → **04:07**; 03:25 → **04:09** | As métricas gravam `MetricaSnapshot`. Painel, relatório de Inteligência e `gerar_alertas` leem o `ScoreColaborador` regravado pelo segundo comando. `app/config/crons.py:436–439`; `app/inteligencia/metricas.py:36–55`; `app/inteligencia/management/commands/calcular_scores.py:104–115`; `app/inteligencia/views.py:138–143,525–542`; `app/inteligencia/management/commands/gerar_alertas.py:72–82`. |
| `reconciliar_grade`, `reconciliar_geofence`, `reconciliar_vinculo`, `detectar_intervalo_ausente` | 06:20 → **06:19**; 06:42/06:44/06:46 → **07:24/07:25/07:26**; 06:47 → **07:29**; 06:48 → **07:30** | Operação lê o diagnóstico da divergência grade/ata, de chamados sem premissa de GPS/vínculo e de furos de intervalo. A primeira entrada roda sem `--apply`, e as outras entram como vigias `--alarme`. `app/config/crons.py:504,529–534`; `app/ponto/management/commands/reconciliar_grade.py:1–8`; `app/ponto/management/commands/reconciliar_geofence.py:19–43`; `app/ponto/management/commands/reconciliar_vinculo.py:25–61`; `app/ponto/management/commands/detectar_intervalo_ausente.py:29–33`. |
| `reavaliar_ausencias_feriado`, `silenciar_chamados_isentos`, `fechar_becos_disputa` | 07:02/07:03/07:04 → **07:37/07:39/07:40**; 07:05 → **07:41**; 07:10 → **07:47** | Operação lê passivos de faltas em feriado/folga, chamados vivos de isentos e disputas fecháveis. As entradas são `--alarme`, com diagnóstico em log e sem aplicação. `app/config/crons.py:661–662,720`; `app/ponto/management/commands/reavaliar_ausencias_feriado.py:27–45`; `app/chamados/management/commands/silenciar_chamados_isentos.py:25–49`; `app/chamados/management/commands/fechar_becos_disputa.py:22–55`. |
| `verificar_nucleo`, `mapa_divergencia`, `auditar_invariantes_chamados`, `pipeline_placar` | 06:50 → **07:27**; 07:07 → **07:42**; 07:18 → **07:56**; 07:40 → **08:40** | Operação lê, respectivamente, divergência de turnos, relatório de correção, HTML `/media/invariantes_chamados.html` e placa

[truncado em 20000 de 24635 caracteres]

## 12/12 12:44 · sessao 326d3bd5c075 · LIMPEZA-2-ALARME-1212-0850 · leitura · origem=Code

RESUMO: achado | proximo: Code conferir e registrar a redução e verificar a c7 pelo contrato fechado | onde: bin/tests/test_fabricante_seco.sh:160

**DECIDIDO PELA LEI CLAUDE.md PARADA 3(c) e MENOS-E-MAIS: reduzir escopo | contestavel.** A c6 e a c7 apontam o mesmo selo com `2 → 2` bloqueios. A decisão é manter a c7 e limitar o aceite aos casos enumerados no LAÇO da c6. As contraprovas da c7 entram na fila de instrumento. A obra fica sem construtor até o Code conferir, aplicar e registrar esta decisão no RELATO. `x_ver_c6.md:1`, `x_ver_c7.md:1`, `CLAUDE.md:166–170`, `CLAUDE.md:203–210`, `x_laco_c6.md:40–47`.

### O que os bloqueios da c7 demonstram

| Bloqueio | Caso do contrato e resultado |
|---|---|
| **Runner com o comando em vários argumentos** | O item **3** exige a linha canônica, cujo comando inteiro chega em um argumento. Ela dá RED. `cron_run.sh exemplo - sh /x/bin/alarme_sem_fatia.sh` é uma forma adicional. A c7 lê só `args[2]`, enquanto o runner junta todos os argumentos restantes e entrega o resultado a `bash -c`. O achado procede para essa forma. `x_laco_c6.md:42`, `x_ver_c7.md:7`, `bin/tests/test_fabricante_seco.sh:210–211`, `bin/cron_run.sh:4–11`. |
| **Aspas concatenadas e impressão via variável** | O item **2** enumera `sh ./alarme_sem_fatia.sh --push`, que dá RED. `sh "/x/bin/"alarme_sem_fatia.sh` é outra forma e passa. Os itens **3 e 4** cobram variáveis que guardam um caminho e impressões `echo` literais. Esses casos passam com os resultados exigidos. Já `X="/bin/echo /x/bin/alarme_sem_fatia.sh"` seguido de `$X` agendado só imprime o caminho e dá RED. Esse falso positivo é real e a forma fica fora da lista. `x_laco_c6.md:41–43`, `x_ver_c7.md:8`, `bin/tests/test_fabricante_seco.sh:180–209`, `bin/tests/test_fabricante_seco.sh:304–328`. |

### O que pode aparecer na agenda

- **Na cópia**, o render produziu 104 entradas ativas, todas com `cron_run.sh`, zero menções aos dois alarmes e zero diagnósticos da c7. As formas contestadas estão ausentes. O `cd … && …` já existe para `noturno.py` e também sai de entradas com `cwd`. `app/config/crons.py:639–646`, `app/config/crons.py:2024–2041`, `app/config/crons.py:2104–2105`, `x_ver_c7.md:37`.
- **No render**, o comando do runner externo sai sempre como um argumento entre aspas simples. `RAW` pode carregar, **dentro** desse argumento, aspas concatenadas, um runner aninhado com vários argumentos ou uma atribuição seguida de expansão, desde que o comando caiba no envelope e produza um rótulo válido. A atribuição em linha própria da agenda e o `sh` direto da contraprova são formas de entrada manual. `app/config/crons.py:107–114`, `app/config/crons.py:1625–1632`, `app/config/crons.py:2024–2041`.
- **No host**, quem puder editar o crontab pode escrever as três contraprovas diretamente. O laudo demonstra como os comandos são interpretados e registra RED pela linha canônica antiga na linha 6. Permissão de edição, agenda atual, backup e D1 [nao verificado]. `x_ver_c7.md:7–8`, `x_ver_c7.md:38`, `bin/crons.sh:18–30`.

### Custo dos quatro desenhos

No render atual, as quatro opções têm zero falsos positivos nos casos medidos ou analisados abaixo. A coluna de texto inocente usa as contraprovas e fixtures. O resultado no host atual fica [nao verificado]. `app/config/crons.py:2024–2041`, `bin/tests/test_fabricante_seco.sh:320–328`, `x_laco_c6.md:22`, `x_ver_c7.md:38`.

| Desenho | Chamada que ainda passa | Texto inocente que reprova | Linhas físicas do selo |
|---|---|---|---:|
| Corrigir os dois pontos da c7 | `cd /copia && ./bin/alarme_sem_fatia.sh --push` dentro do runner segue verde. | Zero nos casos sondados, incluindo a impressão via `$X`. | **363** no esboço em memória, com os três casos novos. `bin/tests/test_fabricante_seco.sh:160–229`, `bin/tests/test_fabricante_seco.sh:304–328`, `x_ver_c7.md:7–8`. |
| Comparar linhas ativas do host com o render e vetar os dois nomes em `CRONS` | Se fonte e host concordarem, um `RAW` com `alarme_sem_fatia.sh --push && /bin/true /x/rotulo.sh` passa. O nome derivado é `rotulo.sh`. | Um `echo` inofensivo presente só no host reprova por divergência. | **258** no esboço em memória, com fixtures de paridade e leitura. `app/config/crons.py:1625–1632`, `app/config/crons.py:2453–2455`, `bin/crons.sh:18–23`, `bin/tests/test_fabricante_seco.sh:238–346`. |
| Veto textual só no cron | `a=alarme_; b=sem_fatia.sh; "./$a$b"` passa porque o nome inteiro está ausente do texto. | Reprova os `echo`, as atribuições sem uso e o rótulo ou log inocente. Também acusa a atribuição na linha 1 onde o contrato exige acusar só a chamada na linha 2. | **277** no esboço do LAÇO anterior. `x_laco_c6.md:28`, `x_laco_c6.md:42–43`, `bin/tests/test_fabricante_seco.sh:315–328`. |
| **Aceitar a c7 e enfileirar as formas adicionais** | O runner com vários argumentos, o `sh` com aspas concatenadas e o `cd … && …` passam. | A impressão via `$X` reprova. Os seis casos verdes contratados passam. | **353**, **zero linhas novas**. `x_ver_c7.md:7–8`, `bin/tests/test_fabricante_seco.sh:320–328`, `bin/tests/test_fabricante_seco.sh:353`. |

A comparação com `CRONS` tem o menor selo no esboço, mas troca o veto contratado por paridade de agenda. A c7 exige a menor mudança entre os desenhos que preservam a prova acordada. A paridade já tem porta própria em `bin/crons.sh`. A lei escrita fixa o rito, a preferência por simplicidade e a prova RED. A fronteira exata das formas manuais é decisão técnica da PARADA 5, apoiada na lista do LAÇO anterior. O literal do corte em `CORTES.md`, `PROMPTS.md` ou `BACKLOG.md` fica [nao verificado]. A lápide registra a retirada do cron de 20 minutos e a migração das provas. `CLAUDE.md:22–25`, `CLAUDE.md:166–170`, `CLAUDE.md:209–212`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`, `bin/crons.sh:18–30`, `app/docs/LAPIDES.md:980–985`, `x_laco_c6.md:7`.

### Contrato final

1. Manter a c7 com veto só em `render()` e `crontab -l`. Registrar o recorte no RELATO antes de novo despacho. `x_laco_c6.md:40`, `CLAUDE.md:203–207`.
2. RED nas duas fontes com `*/5 * * * *` para `./alarme_sem_fatia.sh`, `sh ./alarme_sem_fatia.sh --push`, `sh -e ./alarme_sem_fatia.sh --push`, `env -i sh ./alarme_sem_fatia.sh` e `python3 ./alarme_sessao_ociosa.py`. `bin/tests/test_fabricante_seco.sh:304–313`.
3. RED nas duas fontes para a canônica de 20 min, `X=/copia/bin/alarme_sem_fatia.sh; "$X"` agendado e `X="/copia/bin/alarme_sem_fatia.sh"` seguido de `*/5 * * * * sh "$X"`, com diagnóstico só na linha 2 neste último. `bin/tests/test_fabricante_seco.sh:294`, `bin/tests/test_fabricante_seco.sh:310–318`.
4. Verde nas duas fontes para vazio/comentário, `X` com caminho sem uso, `X=./alarme_sem_fatia.sh` agendado sozinho, `echo "./alarme_sem_fatia.sh"` direto ou no runner e runner com `true`, rótulo `alarme_sessao_ociosa.py` e log `/x/alarme_sem_fatia.log`. `bin/tests/test_fabricante_seco.sh:320–328`.
5. Render `rc=6` dá RED. Host `rc=7` dá AVISO no padrão e RED no exigido. Host legível com a canônica dá RED nos dois modos. `bin/tests/test_fabricante_seco.sh:333–346`.
6. Preservar reimpressão sem carimbo, `cadeia.done` com `rc=0` e `rc=1`, as duas origens isoladas de `dur_s` e as provas migradas de PARADA. `bin/tests/test_fabricante_seco.sh:153–158`, `bin/tests/test_medicao_de_cron_nao_expira.sh:88–97`, `bin/tests/test_parei_estaciona_so_a_obra.sh:220–271`.
7. Fila de instrumento para as três contraprovas da c7, cobertura geral de shell e `bin/`, fatia viva, stdout, B3/disco e provas do RELATO. O279, ticket, nota do aval e pendência condicionada ao D1 são registros do marco. `x_ver_c7.md:7–8`, `x_ver_c7.md:19–20`, `x_laco_c6.md:46`.
8. Encerrar o LAÇO com RED discriminante, bateria da candidata verde e verificador sem bloqueio nos casos acima. Formas adicionais de shell entram na fila. O pouso ainda exige leitura real em modo `1`, backup, D1 com uma única remoção, inteira, Ruff e comboio [nao verificado]. `CLAUDE.md:22`, `CLAUDE.md:146–149`, `x_laco_c6.md:47`, `bin/crons.sh:25–30`.

## 12/12 12:42 · sessao 7293b62cbecb · SELOS-GRAVAM-NA-RAIZ · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: registrar os REDs A/B do furo no selo completo | onde: bin/tests/test_furo_encadeado_ao_cartorio.sh:105

## BLOQUEIO

**2. Evidência A/B — parcial.** O anexo compara a base com a candidata sob falha injetada em cada leitura de `git ls-files` e documenta as sondas de `cp`. Para o furo, o código retira cada carimbo de 2, 3 e 4 separadamente e exige `rc=2`, alarme de exatamente uma falta e nenhuma chamada. A execução integral do selo do furo, o RED anterior à cura e a rejeição dos mutantes do furo pelo motivo esperado ficam [nao verificado]. `x_entrega_c6.md:7` `x_entrega_c6.md:14` `x_ver_c5.md:9` `bin/tests/test_furo_encadeado_ao_cartorio.sh:105`

## Bloqueios fechados da c5

| Nº | Veredito |
|---|---|
| 1 | **Fechado.** No dublê da pista, tanto o `mktemp` quanto o `cp` agora identificam a operação em `stderr` e saem com `1`. Confirmei as duas falhas em memória. `bin/tests/test_suite_pouso_na_pista.sh:30` `bin/tests/test_suite_pouso_na_pista.sh:38` `bin/tests/test_suite_pouso_na_pista.sh:39` |
| 3 | **Fechado.** O novo caso exige que a escrita na classe interna homônima conte fora da porta e que o par externo continue isento. Rodei os 11 casos D4 em memória. Ao retirar só a guarda de classe diretamente no módulo, somente o caso novo falhou e o bloco saiu com `1`. `bin/esmeril_chamado_censo.py:113` `bin/tests/test_esmeril_chamado_censo.sh:155` `bin/tests/test_esmeril_chamado_censo.sh:188` |
| 4 | **Fechado para os dois REDs pedidos.** O anexo registra 29 testes verdes na candidata. O mutante de gravação falhou nas duas asserções da regra: apareceu um `UPDATE` e o mesmo PK mostrou `resolvido` durante o C6, quando devia mostrar `aberto`. Também houve falhas colaterais. O mutante da restauração teve uma única falha: o erro original subiu e a mesma instância ficou em `resolvido`. `x_red.txt:1` `x_red.txt:7` `x_red.txt:39` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:182` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:203` |

## Efeito no dublê e nas provas da base

- **Dublê.** O delta muda apenas o `stderr` nas duas falhas do ramo que recebe o SHA. A sonda em memória confirmou `stdout` vazio e `rc=1` em ambas. O sucesso com SHA ainda imprime o caminho e retorna `0`. A suíte da cópia chama o dublê com `--montagem`, cujo ramo imprime uma linha vazia e retorna `0`. Nenhum caso da suíte atual lê o diagnóstico novo. `bin/tests/test_suite_pouso_na_pista.sh:28` `bin/tests/test_suite_pouso_na_pista.sh:35` `bin/tests/test_suite_pouso_na_pista.sh:364` `bin/suite.sh:93` `bin/suite.sh:848`
- **Base.** Pelo patch integral, as asserções anteriores continuam presentes, incluindo o plantio rastreado do selo de vazios, a ordem e o alarme do furo, os plantios do censo e os casos da pista. A mudança deliberada no que o censo acusa são as duas atribuições exatas da janela, agora declaradas individualmente. A reexecução integral dos casos históricos e o vínculo Git com o commit inteiro ficam [nao verificado]. Os seis blobs tocados conferem com o patch. `x_diff_base_c6.patch:1` `bin/tests/test_selo_nao_nasce_vazio.sh:57` `bin/tests/test_furo_encadeado_ao_cartorio.sh:71` `bin/tests/test_esmeril_chamado_censo.sh:69` `bin/esmeril_chamado_censo.py:74` `bin/tests/test_suite_pouso_na_pista.sh:887`

## FILA

- **Escrita que ainda passa pelos dois testes novos.** Um `WITH … UPDATE` do mesmo PK após a leitura do observador escapa do filtro, que só reconhece `UPDATE`, `INSERT` e `DELETE` no início da consulta. Uma gravação ORM feita apenas no caminho de exceção também passa pelos dois oráculos se o erro original subir e a instância voltar ao estado anterior. O teste excepcional só confere esses dois resultados em memória. São contracasos por leitura, com execução em Django [nao verificado]. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:172` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:182` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:194` `app/chamados/tests/test_e4a2_disparar_e_vigia.py:264`
- **Restauração que ainda passa.** Restaurar só quando o C6 lança `RuntimeError` satisfaz o teste excepcional e deixa a instância com o pós-estado no retorno normal. O primeiro teste termina conferindo SQL e a amostra coletada durante o C6. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:178` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:188`
- **D6.** O censo em leitura mostrou zero escritores fora da porta e os dois órfãos já postos em fila. A linha de base da L-111 é zero, portanto essa comparação ainda deixa o selo vermelho. `bin/esmeril_chamado_censo_de_hoje.txt:29` `bin/tests/test_esmeril_chamado_censo.sh:44` `app/chamados/services/validacao.py:210` `app/chamados/juizes.py:2830`

## 12/12 12:34 · sessao ef3c26222f65 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: fechar o alcance da cura no O62-b e o fundamento da dispensa do piso de 60 | onde: app/ponto/juiz_batida.py:162

O aval manda a guarda consultar `intervalo_cadastrado` e restaurar as fixtures da c14. As fixtures citadas já recuperaram os valores da base na c27. A guarda ainda faz a própria conta, e o juiz, mesmo com `dia`, só usa a lista de pausas daquele dia quando há mais de uma. `x_aval.txt:1` · `app/escala/models.py:598–618` · `app/ponto/juiz_batida.py:156–180`

## 1. O que a c27 devolve

Usei segunda-feira, **07/12/2026**, e mantive `08:00–17:00` nos overrides diurnos. A coluna `marcos_do_dia` mostra `hi, hf, hii, hfi`. O modo é fixo, salvo em **b**. `app/escala/models.py:224–231,243–250,326–345`

| Caso | `intervalo_cadastrado(tipo, dia)` hoje | `pausas_do_dia` e `marcos_do_dia` |
|---|---|---|
| **a.** Padrão `12:00–13:00`, segunda `12:00–12:15` | `(60, 'janela declarada')`. Ignora a lista com um par e calcula `780 − 720 = 60` pelos campos do padrão. | `((12:00, 12:15),)` e `(08:00, 17:00, 12:00, 12:15)`. A pausa do dia tem `735 − 720 = 15` min. `app/ponto/juiz_batida.py:162–176` · `app/escala/models.py:304–308,335–342` |
| **b.** Override sem pausa, modo duração 60, campos de janela vazios | `(60, 'duracao declarada')`. Lê `intervalo_duracao_min`. | `()` e `(08:00, 17:00, None, None)`. A pausa tem duração e hora livre. Se um objeto legado ainda carregar o par escalar, o juiz atual devolve primeiro a duração desse par, mesmo em modo duração. `app/ponto/juiz_batida.py:169–180` · `app/escala/models.py:243–250,304–308,335–345` |
| **c.** Override sem pausa, modo fixo, padrão `12:00–13:00` | `(60, 'janela declarada')`, de `780 − 720`. | `()` e `(08:00, 17:00, None, None)`. O override fixo declara um dia sem janela de pausa. `app/ponto/juiz_batida.py:162–176` · `app/escala/models.py:298–308,335–342` |
| **d.** Padrão sem janela, override `12:00–13:00` | `(60, 'duracao declarada')` com o default de 60 do campo. Com `intervalo_duracao_min=0`, devolve `(0, 'sem intervalo declarado')`. | `((12:00, 13:00),)` e `(08:00, 17:00, 12:00, 13:00)`. O override declara `780 − 720 = 60` min **por janela** nos dois casos. `app/escala/models.py:109–110,304–308,335–342,784–788` · `app/ponto/juiz_batida.py:162–180` |
| **e.** Duas pausas, `09:15–10:40` e `14:15–15:40`, turno `07:00–19:00`, sem override | `(170, 'janela declarada')`, de `(640 − 555) + (940 − 855)`. | `((09:15, 10:40), (14:15, 15:40))` e `(07:00, 19:00, 09:15, 10:40)`. A 4-tupla carrega o primeiro par. `app/ponto/juiz_batida.py:153–168` · `app/escala/models.py:281–308,343–345` |
| **f.** Pausa fixa `23:45–00:15`, turno `19:00–07:00` | No padrão, `(30, 'janela declarada')`, de `15 − 1.425 + 1.440`. Se a mesma pausa estiver só no override e o padrão for `01:00–02:00`, devolve os **60** do padrão. | Nos dois exemplos, `((23:45, 00:15),)` e `(19:00, 07:00, 23:45, 00:15)`. O `dia` é o da entrada às 19:00. `app/ponto/juiz_batida.py:147–176` · `app/escala/models.py:304–308,335–345` |

## 2. Qual autoridade responde

- **Cadastro vivo do dia.** O corte W12X36-HPD diz literalmente: “marcos do plantao vem de horarios_por_dia quando declarado, senao do template”. O leitor de pausas explicita: “OVERRIDE MANDA SOZINHO” e “Dia com override que NAO declara pausa nao tem pausa”. A L-032 diz: “o intervalo CADASTRADO sempre sai da jornada”. A LEI-AKITA 2 diz: “TESTEMUNHA LE, NAO RECALCULA.” A cura da resposta datada é em `intervalo_cadastrado`. Ele deve medir as janelas que `pausas_do_dia(dia)` devolve, inclusive quando há uma só, e distinguir o vazio do modo fixo da duração declarada do modo livre. Assim, **a** dá 15 por janela, **b** dá 60 por duração, **c** dá zero, **d** dá 60 por janela, e **e/f** preservam a soma e a virada. `app/docs/CORTES.md:352` · `app/escala/models.py:281–308` · `app/docs/LEIS.md:80` · `CLAUDE.md:11–16` · `app/ponto/juiz_batida.py:153–180`
- **Dia já gerado.** A L-020 diz: “dia + marcos sao DADO com DNA congelado, irretroativo”. O corte do miolo diz: “a saida/retorno do intervalo sao lampadas do DNA da celula como qualquer outro marco”. O114 registra “Escritor = `gerar_celulas.py:17-62`” e “testemunha = `TipoEscala.marcos_do_dia`”. O119 autorizou `intervalos[ent] = itv.get('pausas') or [(_ii, _if)]`. Isso sustenta ler todos os pares e preservar a ata como fonte do batido. `app/docs/LEIS.md:71` · `app/docs/CORTES.md:424` · `app/docs/PROMPTS.md:343,670` · `app/ponto/management/commands/gerar_celulas.py:88–112` · `app/ponto/juiz_batida.py:375–389`
- **Limite do aval.** O62 entrou “pela L-032 (b) em ponto/juiz_batida.py”. O ramo livre diz literalmente: “Quem le o DNA congelado do dia e este ramo; o template so da o NUMERO.” O62-b deixou em aberto a fonte dos minutos quando o DNA diz livre e o cadastro mudou, inclusive a precedência do override fixo com um ou zero pares. O registro posterior diz “PROIBIDO curar O62-b”. O anexo atual autoriza a guarda a consultar o juiz. A extensão da mudança ao leitor histórico compartilhado precisa de decisão expressa de Ronald. `app/docs/PROMPTS.md:2808,2812–2813` · `app/docs/RELATO.md:4875` · `app/ponto/juiz_batida.py:399–409` · `x_aval.txt:1`

## 3. Chamadores e dinheiro

Há **um ponto de chamada com `dia` e seis sem `dia`** no código de produção e no comando de comparação. A matriz abaixo supõe a cura restrita ao ramo com `dia` explícito. Hoje, omitir `dia` ainda consulta `pausas_do_dia(date.today())` para o caso de múltiplos pares. `app/ponto/juiz_batida.py:147–180,367,409` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/calculador/alimentacao.py:471,579` · `app/ponto/calculador/periodo.py:514` · `app/ponto/management/commands/diff_calculador.py:170`

| Chamador | Resposta com essa cura |
|---|---|
| `periodos_do_dia`, ramo de DNA livre, **com** `dia=celula.data` | Pode mudar `intervalo.minutos` e `fonte`. Exemplo sintético com DNA livre antigo e template atual do caso **a** na segunda: `60 → 15`. O C2 subtrai esse número da jornada medida, então a jornada medida sobe 45 min nesse exemplo. O ramo continua sem inventar horários de pausa. `app/ponto/juiz_batida.py:399–432` · `app/escala/services/cadastro_realidade.py:295–325` |
| `periodos_do_dia`, leitura **sem** `dia` | Preserva `cadastrado_min`, `cadastrado_fonte` e o valor usado no ramo de pausa marcada com batida incompleta. O ramo de DNA fixo sem pausa segue com zero pelo próprio DNA. `app/ponto/juiz_batida.py:366–367,390–432` |
| `MotorBase.__init__`, **sem** `dia` | Preserva o par cadastrado e o insumo de `_intra_minima`. O consumo indireto da ata pelo motor usa os **instantes das pausas**, enquanto a mudança no ramo livre é no **total e na fonte**. `app/ponto/motor_calculo_v2.py:664,737–769,934–950,2058–2084` |
| `rubricas_por_dia`, duas chamadas **sem** `dia` | Preserva `intra_cadastrada_min`, tanto para o tipo recebido quanto para o tipo do vínculo do dia. Esse insumo entra no mínimo da indenização e, pelo suprimido, pode chegar ao limite de HE se o alcance da cura for ampliado. `app/ponto/calculador/alimentacao.py:471,570–606` · `app/ponto/calculador/regras.py:849–871` · `app/ponto/services/fechamento.py:1475–1505` |
| `regua_do_dia` e `diff_calculador`, ambos **sem** `dia` | Preservam respectivamente `Regua.intra_cadastrada_min` e o insumo cadastral do comparador. `app/ponto/calculador/periodo.py:195–208,510–517` · `app/ponto/management/commands/diff_calculador.py:163–170` |

No recorte datado, o efeito demonstrável é no número lido pelo **C2**. O desconto da pausa batida segue os pares, e os insumos diretos de extra e indenização seguem as chamadas sem `dia`. A retenção do export chama `periodos_do_dia(c, None)` e lê os papéis da ata. A rubrica exportada lê `horas_intra_indenizada` do fechamento. Template de produção com os formatos divergentes **a/c/d/f**, incidência e delta efetivo em folha ou TXT: **[nao verificado]**. `app/escala/services/cadastro_realidade.py:300–305` · `app/ponto/motor_calculo_v2.py:737–769,934–950` · `app/folha/export.py:462,1264–1281`

## 4–5. Datas e jornada da guarda

- Usar uma semana fixa. Chaves `0, 1, 2, 3, 4, 5, 6` correspondem a **07, 08, 09, 10, 11, 12 e 13/12/2026**, respectivamente. Validar a forma de todo o HPD e delegar a escolha do horário a `marcos_do_dia(data)`. Usar `_override_do_dia(data)` só para identificar se a ocorrência recebe o rótulo do dia ou `Padrão`. A chave legada `'00'` pode passar na validação de forma e continua fora da seleção normal de segunda. `app/escala/models.py:224–231,326–345,670–699,856–861` · `app/escala/tests/test_hpd_art71.py:11–18`
- Consultar `eh_dia_trabalho(data)` e pular `False`. Na personalizada, julgar só datas que o leitor marca como trabalho. Nas demais, julgar o padrão **uma vez**, na primeira data elegível sem override. Se todas as datas elegíveis tiverem override, o padrão não é usado. Para 12x36/24x48, `None` significa fase desconhecida no **tipo**. Cada weekday pode receber um plantão e deve ter seu desenho validado, sem atribuir trabalho ou folga a um vínculo real. `app/escala/models.py:810–862,1074–1101,1276–1300` · `app/docs/CORTES.md:352`
- A **jornada bruta** vem dos dois primeiros marcos de `TipoEscala.marcos_do_dia(data)`. Exemplo: `08:00–14:30 = 390`, com piso **60**, ainda que a pausa reduza o líquido a 360. Aplicar a virada à duração das pontas e respeitar a convenção existente de turno de 24 h com pontas iguais. A pausa vem separadamente do juiz. O piso fica em `piso_intervalo_art71`: até 240 → 0, de 241 a 360 → 15, acima de 360 → 60. `app/escala/models.py:6–21,326–345,632–636` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:29–37`

## 6. Fixtures da c14 na c27

Comparei os arquivos da base `7f73a7391`, da cópia `65f62fddb` citada no laudo e da c27. A atribuição à c14 vem do laudo e dos deltas entre as cópias. O commit isolado da c14 fica **[nao verificado]**. `x_laudo_c15.md:3,7`

| Testes atingidos | Estado na c27 | [nao verificado]
|---|---|
| `PERSO_MT`, col46. `test_quarta_override_saida_pontual_sem_antecipada` e `test_segunda_padrao_antecipada_real_detectada` | Fixture compartilhada sem `intervalo_indenizavel=True`. Arquivo idêntico à base. `app/ponto/tests/test_motor_escala_marcos_do_dia.py:16–41` |
| `O263_COM` e `O263_COM2`, col297. `test_comercial_desconta_o_intervalo_batido` e `test_MORDE_comercial_sem_intervalo_batido_conta_a_janela_cheia` | Ambos sem a flag extra. O helper também voltou à assinatura original. Arquivo idêntico à base. `app/ponto/tests/test_noturno_desconta_intervalo.py:99,111–115,133–166` |
| `test_criar_perso_defaults` e `test_wizard_perso_hpd` | Ambos voltaram de `09–13` para `09–18`. Arquivos idênticos à base. `app/escala/tests/test_cadastro_tipo_service.py:47–56` · `app/escala/tests/test_wizard_views.py:80–90` |
| `ModoPorHpdTest`. `test_intervalo_declarado_no_hpd_deriva_modo_fixo`, `test_modo_fixo_pelo_hpd_nao_suprime_marcos_do_dia`, `test_dia_util_devolve_os_quatro_marcos_do_hpd`, `test_dia_curto_sem_pausa_segue_com_dois_marcos`, `test_hpd_sem_intervalo_nenhum_continua_duracao` e `test_escalar_declarado_continua_mandando` | Helper e override sem pausa voltaram a `09–18`. O teste escalar perdeu o `hora_fim='18:00'` compensatório. Arquivo idêntico à base. `app/escala/tests/test_intervalo_modo_hpd.py:19–60` |
| `HpdArt71Test`. Na base, `test_intervalo_curto_barra`, `test_intervalo_legal_passa`, `test_meio_periodo_sem_intervalo_passa` e `test_marcos_do_dia_le_intervalo_do_hpd` | `_te` voltou de `08–12` para `08–17`. O meio período real segue `08–12`. **O arquivo ainda difere da base**: os dois primeiros testes foram substituídos por testes de save/quadro e há cobertura adicional. `app/escala/tests/test_hpd_art71.py:11–78` |
| `PersoEscalaresTest`. `test_bordas_derivam_do_hpd_nao_do_literal`, `test_jornada_deriva_do_dia_de_maior_recorrencia`, `test_bordas_explicitas_do_payload_vencem_o_hpd`, `test_sem_hpd_mantem_o_default_historico` e `test_jornada_sem_pausa_em_dia_curto_nao_desconta` | Delta adicional encontrado na comparação: a cópia intermediária acrescentou janelas `12–13` no HPD e nos campos escalares. A c27 restaurou a fixture por duração, inclusive o caso curto. Arquivo idêntico à base. `app/escala/tests/test_wizard_perso_escalares.py:16–51` |

## 7. O `continue` do indenizável

O fundamento localizado para **conceder ou indenizar** é o art. 59-A citado no próprio modelo: “no 12x36 o intervalo pode ser concedido OU indenizado. So vale com previsao (acordo individual escrito ou norma coletiva).” Já a L-031 trata do **intervalo não batido**: “`True` = indeniza so o suprimido”. Para o `continue` geral da c27, que dispensa o piso de 60 com um booleano em qualquer ciclo e sem conferir a previsão, o fundamento autorizador é **[nao verificado]**. Só Ronald pode confirmar o alcance de uma dispensa cadastral ou o requisito que a comprova. A flag já tem um adiamento expresso de consumo pelo motor. `app/escala/models.py:106–110,582–586` · `app/docs/LEIS.md:79,138` · `app/ponto/motor_calculo_v2.py:925–930`

## 8. Contrato da c28

| Arquivo | Mudança |
|---|---|
| `app/ponto/juiz_batida.py:136–180` | Corrigir o ramo datado na origem. Somar `pausas_do_dia(dia)` com 0, 1 ou 2 pares e virada de meia-noite. Duração livre vem do cadastro de duração. Preservar o par `(minutos, fonte)` e a resposta legada sem `dia`. O alcance desse ramo em `periodos_do_dia:409` fica sujeito à decisão sobre O62-b. |
| `app/escala/models.py:577–618,670–699` | Separar validação de forma da escolha das datas. Ler `eh_dia_trabalho`, obter as pontas em `marcos_do_dia` e comparar o piso com os minutos do juiz. Manter `Padrão` só quando usado. Preservar a leitura de semana e de HPD legado. Se a seleção semanal for ilegível, levar o erro de cadastro ao quadro por tipo, sem tomar erro como folga. O `continue` de 60 fica sujeito à decisão do item 7. `app/escala/models.py:824–828` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:72–82` · `app/relatorios/pendencias.py:143–156` |
| `app/escala/tests/test_hpd_art71.py:27–78`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:12–102`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:29–91,183–257` e `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:75–183` | Fixar a matriz abaixo no juiz, no save e no quadro. O quadro já consome a mesma lista de violações e projeta o piso 60. As fixtures restauradas servem como teste de regressão. `app/relatorios/pendencias.py:135–156` · `x_aval.txt:1` |

**RED pela regra, com cadastro e resposta esperada**

| Cadastro | Resposta esperada |
|---|---|
| Segunda fixa `08–17`, escalar `12–13`, HPD `12–12:15`, flag falsa | Juiz `15` por janela. Save recusa `15 < 60`. Quadro exibe `Seg, 15, 60`. Variante HPD com `12–13`, escalar vazio e duração `0` dá `60` por janela e passa. `app/escala/models.py:6–21,298–308` · `app/escala/tests/test_hpd_art71.py:27–40` |
| Personalizada `09–18` em duração 60, HPD sem janela. Variante com envelope escalar sintético `06–19` e HPD fixo válido | Primeiro caso passa com 60. Segundo julga só os dias do HPD e passa sem ocorrência `Padrão`. Um override curto de pausa em folga de uma semanal fica fora da guarda. `app/escala/models.py:326–345,824–861` · `app/escala/services/cadastro_tipo.py:63–71,74–86` |
| Padrão trabalhável `07–19`, duração `0`; padrão fixo `08–17` com duas pausas de 30; turno `19–07` com pausa `23:45–00:15` | Respectivamente, recusa e lista `0 < 60`, aceita `30 + 30 = 60`, e recusa e lista `30 < 60`. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13–25` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:63–65` · `app/ponto/juiz_batida.py:162–176` |
| Override fixo sem pausa em `08–12` e em `08–13`, com padrão `12–13` | Ambos têm zero no dia. O de 4 h passa. O de 5 h falha no save com piso 15 e fica fora do quadro de 60. Para os testes de dispensa no piso 60, o resultado positivo depende do fundamento do item 7. `app/escala/models.py:6–21,298–308,582–586` · `app/relatorios/pendencias.py:135–140` |

**Quatro mutantes**

1. Voltar a aceitar a lista do dia só com `len(pausas) > 1`. O override de 15 vira 60 e o RED da segunda falha. `app/ponto/juiz_batida.py:162–176`
2. Omitir `dia` na chamada da guarda. A mesma segunda julgada com o relógio em weekdays distintos tem de continuar dando 15. `app/ponto/juiz_batida.py:147–159` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157–183`
3. Voltar a incluir todos os HPDs e o padrão indiscriminadamente. O padrão sintético da personalizada e a folga semanal passam a produzir ocorrências indevidas. `app/escala/models.py:602–618,824–861`
4. Herdar a janela escalar quando o override fixo retorna vazio. O caso de 5 h passa indevidamente no save. `app/escala/models.py:298–308,335–342` · `app/ponto/juiz_batida.py:169–179`

O aceite pede RED pelo resultado da regra, os quatro mutantes mortos, suíte da cópia e **opus final novo** sobre a cura. Os retornos da tabela foram conferidos em memória com os corpos das funções da c27. Suíte, mutantes executados e efeito em produção: **[nao verificado]**. `CLAUDE.md:22–25,39–42` · `app/docs/LEIS.md:147` · `x_aval.txt:1`

## 12/12 12:33 · sessao 65911f45b6fe · CRON-MORTO-APARECE-1212-1226 · leitura · origem=Code

RESUMO: achado | proximo: selar o RC 1 do elo e publicar as flags no ESTADO e no RELATO | onde: bin/encadeado.sh:102-107

### A. Entrada e alcance

**O elo que chega a executar já passa pelo juiz de morte.** A cópia chama `cron_run.sh` nas duas saídas de execução do `encadeado.sh`, com ou sem `ENC_LOG`. Isso diverge da explicação do anexo para `lavrar_retrato_folha`. A versão efetivamente executada em produção e a causa da falta de flag de 06/12 a 12/12 ficam [nao verificado]. `bin/encadeado.sh:102-107`, `app/config/crons.py:1757-1772`, `x_aval.txt:1`

- **Linha direta, por empresa e RAW do host.** O render da cópia deu **107 linhas envelopadas**: 68 diretas, 24 por empresa e 15 RAW. São **0 linhas** fora do juiz para o comando agendado. Em **3 linhas**, as de `processar_cartorio` para as empresas 2, 3 e 4, o disparo de `encadeado.sh --corrente` vem depois do `;`, fora do envelope da raiz. Cada elo que começa usa o próprio envelope. `app/config/crons.py:17,669-671,1592-1603,2012-2042`, `bin/encadeado.sh:102-107`
- **Elo encadeado e lavra por dia.** São **16 elos declarados e 0 corpos de elo fora do juiz**. Os 16 podem sair antes de executar, por trava, carimbo já existente ou espera vencida. A lavra diária do retrato é um desses elos: uma execução com `emp=-` percorre internamente as empresas visíveis. A lavra do dia de `lavrar_abriu_nao_bateu.sh` entra como RAW e o envelope recebe o status final do script. `app/config/crons.py:317,1643-1932,1982-2002`, `bin/encadeado.sh:71-107`, `app/folha/management/commands/lavrar_retrato_folha.py:48-79`, `bin/lavrar_abriu_nao_bateu.sh:9-24`
- **Os 16 elos** são `apurar_furos_diarios`, `disparar_perguntas_competencia`, `reconciliar_perguntas_orfas`, `lavrar_deslogados`, `lavrar_he_pendente`, `recusar_ponta_pequena`, `vigiar_txt_dominio`, `lavrar_retrato_folha`, `vigiar_pausa_export`, `vigiar_retido_calado`, `vigiar_fio_morto`, `vigiar_carimbo_sem_registro`, `vigiar_ausencia_x_veredito`, `vigia_pareador_celula`, `lavrar_cxr_do_motor` e `selo_leitores_no_mesmo_numero`. O encaixe na origem já existe: o envelope fica **depois** das guardas, na execução real de cada comando. `app/config/crons.py:1643-1932`, `bin/encadeado.sh:82-107`

### B. Censo de escrita e leitura

| Registro | Quem escreve | Quem lê |
|---|---|---|
| `logs/crons_quebrados/<nome>_<empresa>.flag` | `cron_run.sh` faz `touch` após o comando de abertura da pauta retornar com sucesso e `rm` após a recuperação retornar com sucesso. | O próprio `cron_run.sh` consulta a existência para evitar reabrir e para decidir se chama a recuperação. `bin/cron_run.sh:29-36` |
| Pauta `[CRON QUEBRADO]` | `cron_quebrado.Command.handle()` chama `avisar_quebra()` ou `avisar_recuperacao()`. As duas passam pelas portas de escrita de Pauta. | `_vivas(nome, emp)` lê as pautas vivas de TI para deduplicar e fechar. A caixa de Pautas lê pela porta `listar_por_aba()`. `app/core/management/commands/cron_quebrado.py:21-38`, `app/core/services/crons_quebrados.py:51-83`, `app/pautas/views.py:33`, `app/pautas/services.py:334-354` |
| `app/logs/placar.jsonl` | `cron_run.sh` acrescenta uma linha com nome, empresa, início, fim, duração e exit. **O elo que executa já grava essa linha.** | `crons_quebrados()` lê a última corrida por `(nome, empresa)` em 26 h. `placar_code.sh` consome o total de `--contar`. `pipeline_placar.medidos()` lê as corridas, mas monta os esperados só de `CRONS`, então um elo medido pode sair como órfão. `crons_duracao.py` lê as corridas 0 e 2 para medir duração. `bin/cron_run.sh:5-13`, `bin/encadeado.sh:102-107`, `app/core/services/crons_quebrados.py:20-48`, `bin/placar_code.sh:477-482,558`, `app/core/management/commands/pipeline_placar.py:40-83,112-139`, `bin/crons_duracao.py:77-100` |
| `logs/fim/<nome>.<empresa>.<dia>` | `cron_run.sh` grava o instante de fim nos exits 0 e 2. | `encadeado.sh` testa o próprio carimbo diário e os carimbos das empresas do gatilho. `bin/cron_run.sh:15-26`, `bin/encadeado.sh:77-97` |

O **juiz de morte que abre e fecha** é o bloco de topo do script `bin/cron_run.sh:29-36`, sem função nomeada. `crons_quebrados()` é o leitor retrospectivo do placar. O exit do comando é capturado em `RC` e devolvido pelo envelope. A corrente o captura em `_rc`, registra o elo em `_corrente.<raiz>.log` e devolve só **o último não zero**, que pode ser `2` de um elo posterior. É nesse retorno agregado que se perde a identidade da falha. O exit individual já ficou no JSONL. `bin/cron_run.sh:11-13,29-38`, `bin/encadeado.sh:40-68`, `app/core/services/crons_quebrados.py:24-48`

### C. Códigos pela lei escrita

- **0 e 2 recebidos pelo envelope** carimbam o fim e fecham eventual quebra da chave. **Qualquer outro status recebido** abre quebra e deixa o fim sem carimbo. A regra também se aplica a `143` se o filho devolver esse status e o envelope sobreviver. Se o próprio envelope for terminado antes do pós-comando, ele só tem a limpeza da marca em `EXIT`. O comportamento do sinal no caso de produção fica [nao verificado]. `bin/cron_run.sh:8-13,19-38`
- **Dependência pendente no prazo** dá `2` e alarme em log antes de chamar o envelope. **Trava ocupada ou carimbo próprio já presente** dá `0` antes de chamar o envelope. Nenhum desses atalhos abre ou fecha a flag do elo. `bin/encadeado.sh:82-100`
- **Orçamento** determina o prazo da espera. Na cópia, duração ausente levanta no render da corrente, e falha de render ou corrente vazia vira `2` no log da corrente. Um código próprio para “pulo de orçamento” fica [nao verificado]. `app/config/orcamento_cron.py:17-29,32-50`, `app/core/management/commands/crons.py:41-48`, `bin/encadeado.sh:44-53`

### D. A volta e a chave por empresa

Um `0` ou `2` da **mesma chave** chama `--recuperou`, fecha as pautas vivas correspondentes e, se o comando confirmar sucesso, remove a flag. Empresa 2 quebrada e empresa 3 boa ficam separadas no arquivo, na pauta e no placar. Nas **nove execuções de `supra_juiz`**, porém, as três variantes de argumentos de **cada** empresa partilham a chave. Uma variante boa pode fechar a quebra de outra variante da mesma empresa. Já o retrato encadeado tem uma só chave `lavrar_retrato_folha_-` para a execução de frota. `bin/cron_run.sh:29-36`, `app/core/services/crons_quebrados.py:41-47,51-54,76-83`, `app/config/crons.py:649-656,1749-1752`, `bin/encadeado.sh:102-107`

### E. ESTADO

`bin/relato.sh` chama `bin/gerar_estado.py::gerar()`. O gerador hoje lê a fotografia de Disco e a de Fio morto, e o molde ainda não contém a linha de crons. O `--contar` existente lê o **JSONL**, com janela de 26 h, e entrega o início da última corrida. Para `crons quebrados: N (nome, desde)`, o encaixe proposto é junto de Fio morto, lendo as flags ativas do host. O `desde` pode vir do `mtime` da flag original: o primeiro `touch` registra a abertura confirmada, e falhas seguintes deixam a flag existente em paz. Esse horário mede a abertura da flag. Para uma quebra que nunca teve flag, o `desde` fica [nao verificado]. `bin/relato.sh:50-53`, `bin/gerar_estado.py:254-262,321-322,339-365`, `app/core/services/crons_quebrados.py:17,24-48`, `bin/cron_run.sh:29-35`

### F. Topo do RELATO

O escritor canônico é `app/core/esteira_vigia.py`, com trava e troca atômica. `no_topo()` insere o censo. O precedente de **subir, substituir e descer** uma linha automática é `disco_estado.no_topo_disco()`: usa `linhas_do_topo()`, preserva a faixa de censo e as duas linhas do Stop, e insere abaixo delas, dentro do bloco. O bloco acaba na primeira seção `## ` ou no segundo `# RELATO` que encerra o bloco. `app/core/esteira_vigia.py:850-896,919-937`, `bin/disco_estado.py:413-446`, `bin/hook_stop_fila1.py:540-569,585-591`

A forma proposta é **`PAREI: PRODUÇÃO — CRON-VIGIA <nome>/<empresa> desde <data>`**, abaixo da janela, enquanto houver flag com **mais de 24 h**. Validei em memória que essa forma está dentro do bloco, mantém a janela e não estaciona obra, mesmo quando o nome coincide com um item andável. `PAREI: !` e `lei:` podem estacionar a obra nomeada. O turno só volta por essa regra quando há pelo menos um `!` e nenhuma obra despachável. `ESPERANDO:` é outra porta e exige prova de produtor. A volta do cron retira a linha de produção pelo mesmo escritor. `x_aval.txt:1`, `bin/hook_stop_fila1.py:986-1019,1757-1802`, `bin/disco_estado.py:429-446`

### G. Primeiro dia

**Lista e total de crons quebrados hoje: [nao verificado].** A cópia veio sem `logs/` e `app/logs/`. O único nome trazido no anexo é `lavrar_retrato_folha`, com RC 1 relatado de 06/12 a 12/12 e sem flag no relato da sonda. Se continuar saindo 1 pelo envelope e a abertura da pauta retornar com sucesso, aparece no ESTADO no próximo ciclo de publicação. Sobe ao topo quando a flag passar de 24 h. O trecho de 06/12 em diante, sozinho, não fornece um carimbo de abertura. `x_aval.txt:1`, `.gitignore:53`, `app/.gitignore:3`, `bin/cron_run.sh:29-35`, `bin/hasner-relato.timer:6`

### H. Contrato por peça

| Peça | Arquivos de escrita propostos | Aceite |
|---|---|---|
| Prova do elo | Novo `bin/tests/test_cron_vigia_elo.sh` | Exercitar `--corrente` com carimbos válidos e envelope real em fixture. Elo com RC 1 deixa JSONL, flag e pedido de pauta, com carimbo de fim ausente. Nova falha preserva o `desde`. Volta com 0 ou 2 fecha a mesma chave. `bin/encadeado.sh:44-68,82-107`, `bin/cron_run.sh:11-38` |
| ESTADO | `bin/gerar_estado.py` e novo `bin/crons_quebrados_estado.py` | Um leitor de flags para os dois consumidores. ESTADO imprime `crons quebrados: N (nome, desde)`, com empresa quando houver. Flag antiga segue visível enquanto existir. `bin/gerar_estado.py:254-262,355-365`, `bin/cron_run.sh:29-35` |
| RELATO | `bin/relato.sh`, `bin/disco_estado.py` e novo `bin/tests/test_cron_vigia_topo.py` | Reusar a operação de atualização do topo do Disco, com marcador próprio e a mesma trava. Inserir ao passar de 24 h, atualizar sem duplicar e retirar na recuperação. Preservar faixa, janela e linhas de outras obras. `bin/relato.sh:41-53`, `bin/disco_estado.py:413-446`, `bin/hook_stop_fila1.py:540-569` |

**RED e quatro mutantes.** Na base, o cenário do RC 1 já tem caminho para acender a flag. O RED da obra deve exigir que **essa mesma flag** apareça no ESTADO e, depois das 24 h, no topo. Os quatro mutantes propostos são: **1.** executar o elo direto, pulando o envelope. **2.** tratar RC 2 como morte. **3.** tirar a empresa da chave. **4.** inserir o aviso acima da janela do Stop. Os selos completos e os mutantes não foram executados nesta leitura. `bin/encadeado.sh:102-107`, `bin/cron_run.sh:22-38`, `bin/gerar_estado.py:355-365`, `bin/disco_estado.py:429-446`

**Wrapper e arquivos comuns.** `bin/hook_stop_fila1.py`, `bin/disjuntor.py` e `bin/deploy.sh` estão na `JUIZ-FECHADA`. Um selo em `bin/tests/` que nomeie o hook também entra, inclusive pela versão da base. Isso alcança `test_disco_estado.sh`, `test_parei_estaciona_so_a_obra.sh` e o selo proposto do topo se chamar o hook pelo nome. `app/config/crons.py` é fechado pela tag `p_crons`. A grade, `bin/encadeado.sh`, `app/config/orcamento_cron.py` e `test_furo_encadeado_ao_cartorio.sh` são pontos comuns com CRON-NAO-CABE. O contrato de carimbos também é comum à CRON-15-FIM-B. `bin/cron_run.sh` é comum a DEPLOY-ESPERA-CRON. `bin/gerar_estado.py` e `bin/relato.sh` já estão previstos na VIGIA-ORFAS-NO-ESTADO. Os arquivos de RETRATO-CAI-NO-LINK ficam [nao verificado]. `bin/codex_pergunta.sh:273-302,347-357`, `bin/tests/test_disco_estado.sh:29-32`, `bin/tests/test_parei_estaciona_so_a_obra.sh:313-322`, `app/docs/RELATO.md:490,1654-1656`, `app/docs/BACKLOG.md:877,2176`, `app/docs/TICKETS.md:1164`, `x_aval.txt:1`

_12724 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
