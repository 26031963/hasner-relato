# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 18:18** · publicado em **10/12/2026 18:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 18:18 · sessao d5948b518aeb · TOLERANCIA-SEM-LEITOR · construtor · origem=Code

Apliquei o c1 na cópia e conferi os 35 arquivos pelos hashes do anexo. A única edição da c2 foi o teste do dia misto. Com 480 min previstos e 476 trabalhados, a L-093 reduz o atraso de 8 para 4 min. A saída antecipada fica em 0 e a HE50 em 4 min. [Teste](ponto/tests/test_tolerancia_pelo_cadastro.py:82) · [L-093](docs/LEIS.md:111) · [Cálculo do teto](ponto/motor_calculo_v2.py:1322)

**Verificação local.** Os 45 testes passaram em execução isolada, com substitutos para o Django indisponível no ambiente. O Ruff passou nos 31 arquivos Python tocados. Contra a base, os seis casos do teste de cadastro falharam por asserção. Com a expectativa antiga do c1, passaram 44/45. A suíte Django integral e o DIFF da competência 11 para 8069 e HE ficam **[nao verificado]**. [Casos do cadastro](ponto/tests/test_tolerancia_pelo_cadastro.py:67) · [Configuração do Ruff](ruff.toml:1) · [Aval](docs/PROMPTS.md:3635)

**Mutantes.** Os seis foram executados em memória e falharam por asserção. A correspondência exata dos cinco primeiros com as receitas do c1 fica **[nao verificado]**.

| Mutação | Resultado que derrubou o teste | [nao verificado]
|---|---|
| Retirar o limite por marcação | Apurou `(0, 0, 0)` onde a fronteira exige `(6, 4, 0)`. [Teste](ponto/tests/test_tolerancia_pelo_cadastro.py:107) |
| Retirar o limite diário | Perdoou os 15 min de HE com cadastro de 8/14. [Teste](ponto/tests/test_tolerancia_pelo_cadastro.py:100) |
| Usar 10/20 quando o cadastro está vazio | Perdoou os dois desvios de 9 min. [Teste](ponto/tests/test_tolerancia_pelo_cadastro.py:74) |
| Restaurar a franquia semanal de 10 min por dia apurado | Zerou os 15 min de HE da sexta. [Teste](ponto/tests/test_tolerancia_pelo_cadastro.py:77) |
| Pintar cada marca isoladamente | Pintou as quatro marcas como `ok`. [Teste](ponto/tests/test_tolerancia_pelo_cadastro.py:90) |
| Anular `_aplicar_teto_pontualidade` | Apurou `(8, 0)` em vez de `(4, 0)`. A asserção de HE continuou verde. [Teste](ponto/tests/test_tolerancia_pelo_cadastro.py:82) · [Chamada no turno partido](ponto/motor_calculo_v2.py:3481) |

O motor ficou com o hash de blob `8f158f817ba961ce0cf4c4edd26f23d392681a78`, igual ao do c1. As linhas afetadas pelo c1 na cópia são `47` (âncora da remoção), `1905`, `2190–2192`, `2209` (âncora), `2244–2253`, `2360–2365`, `2461–2468`, `3151–3154`, `3295–3297`, `3353`, `3364–3365`, `3371–3372`, `3432–3438`, `3452` (âncora), `3458–3460`, `3465` e `3702–3710`. [Motor](ponto/motor_calculo_v2.py:47)

**Commit pendente.** O índice Git da cópia aponta para `/home/ronald/saas-hasner/.git/worktrees/wt-codex-tolerancia-sem-leitor-180533/index`, fora das raízes autorizadas de escrita. A cópia segue na base `3a19d37ec26e29840ae2b6e8880596e09aa81f3d`, com as alterações na árvore de trabalho. O censo abaixo foi refeito na cópia. A certificação cabe ao Code e ao opus verificador. [L-126](docs/LEIS.md:147) · [Porta](core/regua_cct.py:401) · [Adaptador do motor](ponto/tolerancia.py:24) · [Glossário](docs/GLOSSARIO.md:11)

```text
LEI-AKITA: origem=core/regua_cct.py (porta única da tolerância pelo cadastro), testemunha=motor lê a porta, RED=app/ponto/tests/test_tolerancia_pelo_cadastro.py, quem-mais-le=chamados/rotulos.py e serviços/UI de chamados; escala/regua_defesa.py, escala/utils.py e escala/services/leitor_celula.py; ponto/calculador/{alimentacao,periodo,regras}.py, juizes novos=0, padrao=Single Source of Truth (fonte única)
OBRA: TOLERANCIA-SEM-LEITOR
```

**RESUMO:** commit pendente | testes 45/45 em execução isolada | mutantes 6/6 mortos por asserção | 35 arquivos abaixo. [Teste da obra](ponto/tests/test_tolerancia_pelo_cadastro.py:67)

- `app/chamados/` — `rotulos.py`, `services/validacao.py`, `templatetags/chamados_tags.py`, `tests/test_lote_seguro_envelope.py`, `tests/test_ui_resposta_diz_o_que_e.py`.
- `app/colaboradores/` — `legenda_calendario.py`, `services/calendario.py`, `tests/test_calendario_um_juiz.py`.
- `app/core/` — `regua_cct.py`, `tests/test_contract_parametro_nao_mente.py`, `views_config.py`.
- `app/escala/` — `regua_defesa.py`, `services/leitor_celula.py`, `tests/test_grade_fuzz.py`, `tests/test_juiz_do_par_ata_casa_pelo_turno.py`, `tests/test_t4_lei_lampada_delta.py`, `utils.py`.
- `app/ponto/` — `calculador/alimentacao.py`, `calculador/periodo.py`, `calculador/regras.py`, `janela_he.py`, `motor_calculo_v2.py`, `services/cartorio.py`, `tolerancia.py`.
- `app/ponto/tests/` — `test_calculador_regras.py`, `test_f0_conformidade.py`, `test_janela_he_saida.py`, `test_o280_bateria_da_lei.py`, `test_os6_turno_aberto_saida.py`, `test_tolerancia_he.py`, `test_tolerancia_pelo_cadastro.py`.
- `app/templates/` — `colaboradores/partials/_calendario_grade.html`, `core/config/sindicato_form.html`, `core/glossario.html`, `core/manual.html`.

## 10/12 18:16 · sessao 0863b6939442 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei o [r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md) com a triagem das dez falhas, as respostas pela regra, os resultados dos testes e a mensagem de commit. A triagem atribui nove falhas à obra e identifica uma fixture de feriado dependente do relógio. O resultado dessa fixture na main está [nao verificado]. [Tabela de causas](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:13) [nao verificado]

**PEDE !** para corrigir o retorno da janela do Partido. A sonda ainda mede 43 minutos fora num par de 11. A correção precisa limitar o recorte ao par efetivo e fica fora do aval atual. [Local e motivo](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:39)

Os mutantes restauraram os 60 minutos no RED7 e a 1 hora no DiaPago, zeraram o controle de 90 minutos cadastrados, devolveram os atrasos a zero, devolveram a cauda a 21/11, retiraram o B-I28 da cobertura, reintroduziram os dois B023 e removeram a declaração de `c9`. Este último foi verificado por inspeção do tipo em memória. [Mutantes e resultados](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:49)

Ruff 0.17.4 passou com `rc=0`. A suíte parou no import de `django.core`, e o mypy estava ausente. A validação oficial segue [nao verificado]. [Comandos e resultados](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:58) [nao verificado]

## 10/12 18:13 · sessao 87a5606652f1 · AVAL-CONFERIDO-NO-CENSO-0712-1345 · verificador · origem=Code

1. **DIVERGE na referência.** A premissa confere. No `main`, `.claude/agents/verificador.md:4` lista as ferramentas sem `Write` e `:7` proíbe expressamente a escrita. A linha `:8` manda ler as leis e a `:11` pede conferir quem mais lê. `x_aval.md:1`, `x_medido.md:28–35`.

2. **CONFERE.** O `APROVADO` contém a linha literal abaixo. A medição e o recálculo em memória com `digest_guardado`, usando os registros reconstruídos da cópia e do patch, deram o mesmo SHA-256. `x_aprovado_a6efb7f2.md:1–4`, `x_medido.md:18–23`, `bin/disjuntor.py:2451–2474`.

   ```text
   APROVA-DIFF AVAL-CONFERIDO-NO-CENSO-0712-1345 guardado=ff8cc8dbfbb9b0d84384f6e275dc7c9929397d97cdf1eed0fdde18bdac868e08
   ```

3. **DIVERGE.** As duas proibições do aval são incompatíveis para esse merge. `x_aval.md:1`, `x_medido.md:2–23`.

   | Arquivo | `main...6face2de7` | Merge staged |
   |---|---|---|
   | `.claude/agents/verificador.md` | Sim | Sim |
   | `.claude/skills/codex-e-agentes/SKILL.md` | Sim | Sim |
   | `bin/disjuntor.py` | Sim | Sim |
   | `bin/tests/test_verificador_grava_so_laudo.sh` | Sim | Sim |
   | `bin/tests/test_wrapper2_lista_fechada.sh` | Sim | Sim |
   | `bin/tests/test_disjuntor.sh` | — | Sim |

   Fonte dos caminhos: `x_medido.md:2–16`.

   O sexto arquivo tem o mesmo blob `239eed96e` no `main`, em `6face2de7` e na base comum. O staged traz o blob `98974fd9b`, com o `cd` para o diretório neutro e o caso `cwd_neutro`. Esse delta entra no digest `ff8cc8db…`. Retirar apenas esse delta dá `b0519031a084635952d644537e95a277e5e16c9f8c221e3147863dd2814686f3`. Portanto, pousar o staged com o digest aprovado excede os cinco arquivos, e limitar o merge aos cinco invalida o recibo aprovado. `x_medido.md:17–23`, `x_diff_staged.patch` (hunks de `bin/tests/test_disjuntor.sh`, linhas novas 38–42 e 1844–1850), `bin/disjuntor.py:2452,2462–2474,2547–2558`.

4. **CONFERE quanto à nova porta.** A cópia dá `Write` ao verificador final para o laudo da própria obra. A guarda depende de o disjuntor estar ligado. Estado da chave, autoria e horário do `APROVADO` no transcript, deploy e recibos posteriores de CUSTO e VERMELHO-DE-BASE: [nao verificado]. `.claude/agents/verificador.md:4,8`, `bin/disjuntor.py:3678–3680,3779–3783`, `x_aval.md:1`.

VEREDITO: DIVERGE o digest aprovado exige um sexto arquivo fora do escopo do aval (`x_aval.md:1`, `x_medido.md:2–23`).

## 10/12 18:05 · sessao cc99edd01331 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · censo · origem=Code

**Classificação (b). O teste tem relógio solto na criação do chamado.** A data do feriado é fixa, mas o `post_save` pode lavrar a célula antes da reavaliação. Em 10/12/2026, o corte da fixture é **17h em `America/Sao_Paulo`**. A divergência entre a ata e o juiz do feriado já existe na main. `3a19d37ec`, `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35,42,99–105`, `app/chamados/signals.py:222–230`, `app/ponto/services/cartorio.py:2230,2239–2252`, `app/config/settings/base.py:94`.

### 1. O que as árvores têm em comum

| Comparação | Resultado do `git merge-base` |
|---|---|
| FOLHA `608330adc`, INTERVALO `e2111b99b` e PAR `6cac8e3a6` | `91c8ff302` |
| As mesmas três mais DIA `16850fd53` | `91c8ff302` |
| DIA × FOLHA / INTERVALO / PAR | `83c7e0991` / `91c8ff302` / `c865fd4a5` |

A interseção dos três `git rev-list 16850fd53..<hash>` é vazia. O diff comum às três tem apenas documentação e a remoção de `app/r.md`. A foto `16850fd53` tem pai `83c7e0991`, que também é o segundo pai do merge `1bed50241`. `3a19d37ec` é filho de `1bed50241`. Entre a foto do DIA e os dois hashes da main, o diff é documental. O teste tem o mesmo blob nos seis hashes. `bin/suite.sh:633`, `app/docs/RELATO.md:1176,1222,1232`, `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:94–105`.

O teste grava o feriado municipal de Londrina em **10/12/2026**, uma célula 5×2 com `trabalha=True` e um chamado com essa data no `contexto_json`. `dia_do_fato` lê o ISO gravado. `espurios` pergunta a `fatos_do_dia`, que reconhece o feriado pelo município do vínculo e classifica o chamado como candidato ao fecho. A leitura do relógio acontece antes, no sinal síncrono da criação do chamado. Em data futura ou antes das 17h do próprio dia, o cartório pula a lavra. A partir das 17h, pode gravar `tipo_dia='trabalho'` e lâmpadas apagadas a partir da célula da fixture. `3a19d37ec`, `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35–44,70–79,98–103`, `app/chamados/juizes.py:119–126`, `app/core/feriados.py:160–166`, `app/ponto/precedencia.py:376–387`, `app/chamados/services/feriado_reavaliar.py:31–40`, `app/escala/servico_jornada.py:79–101`, `app/ponto/services/cartorio.py:1384,1431–1459,2239–2252`. Na FOLHA `608330adc`, o corte está em `app/ponto/services/cartorio.py:2253`.

### 2. A linha que conserva `aberto`

O `aberto` é gravado pela fixture em `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:72`, desde `fd65df6d8b`. Com lâmpada apagada, `_celula_furada` devolve `True`. O **`return not _f`** devolve `False` antes de chegar à consulta de feriado, e `reconciliar()` sai antes de `_gravar_estado`. Sem lâmpadas na ata, `_celula_furada` devolve `None` e a consulta de feriado é alcançada. `app/chamados/juizes.py:571–575` em `608330adc`, `e2111b99b`, `16850fd53`, `1bed50241` e `3a19d37ec`, e `:566–570` em `6cac8e3a6`. `app/chamados/models.py:680–683,805,838,1366–1373` nos seis hashes.

`bdfad18fe7` escreveu o retorno antecipado em `app/chamados/models.py:762` naquele commit. **`7f69762793` introduziu o bloqueio nesta rota**, ao ligar `reconciliar()` à guarda da premissa e pôr a consulta ao feriado depois daquele retorno. O commit é ancestral dos seis hashes. `7f69762793:app/chamados/models.py:452,478,871,875`.

### 3. Classificação e sítio

- **(b) explica a diferença das rodadas.** Os carimbos Git de 14:40, 17:10, 17:22 e 17:38 caem em lados opostos do corte. A hora efetiva do método, a ata de cada rodada e uma execução isolada em `1bed50241` ou `3a19d37ec` ficam [nao verificado]. `app/ponto/services/cartorio.py:2247–2252` em `16850fd53`, `e2111b99b`, `6cac8e3a6`, `1bed50241` e `3a19d37ec`, e `:2249–2254` em `608330adc`.
- **(a) divergência latente na main.** O sítio da obra própria é `ChamadoColaborador.premissa_regularizada`, no encontro da leitura da ata com `feriado_reavaliar.espurios`. Ocorrência em produção [nao verificado]. **(c) descartada para esse caminho**, que já está presente na árvore do DIA e na main. `16850fd53`, `1bed50241`, `3a19d37ec`, `app/chamados/models.py:1366–1373`, `app/chamados/services/feriado_reavaliar.py:34–40,52–53`.

**Escritores** — A fixture grava `aberto`, o cartório lavra a ata e `_gravar_estado` persiste `resolvido` quando o fecho é autorizado. `3a19d37ec`, `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:70–73`, `app/ponto/services/cartorio.py:1431,1456`, `app/chamados/models.py:242,683`.

**Leitores e decisões** — `dia_do_fato` lê a data, `fatos_do_dia` decide a faixa, `espurios` seleciona o candidato e a guarda da premissa decide se o fecho passa. `3a19d37ec`, `app/chamados/juizes.py:119–126`, `app/ponto/precedencia.py:376–387`, `app/chamados/services/feriado_reavaliar.py:34–40`, `app/chamados/models.py:805,838`.

**Perguntas de lei** — Nenhuma para explicar este vermelho. `3a19d37ec`, `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:94–105`, `app/chamados/services/feriado_reavaliar.py:34–40`.

## 10/12 18:05 · sessao 044d3d79cd18 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

HEAD `3b1f4a4e9ec92cd6d9899a94fe6d26fb8a9a3131` · `git diff --stat` · `app/core/tests/test_medida_turno_do_par.py | 4 +++-` · 1 arquivo, 3 inserções, 1 remoção. A alteração ficou na cópia de trabalho conforme a proibição de `git commit` no brief.

Escolhi **(b)** e registrei `main` e `medir_frota` em `CLASSIFICAR['B2_menos_B1']`. As duas funções usam `localdate(agora)` para escolher o dia de referência da sonda. A catraca publica essas chamadas como candidatas B2 e mantém os contadores em A1/B1. `scripts/folha_c20_custo_e_diff.py:88,230`, `core/medida_turno_do_par.py:217–226,425–439`, `core/tests/test_medida_turno_do_par.py:472–474`.

- **Cópia c20.** O teste falhou antes da edição com as duas entradas ausentes no diff completo. Depois, os 43 testes do módulo passaram sem banco. Cada mutante removeu uma das duas entradas de `CLASSIFICAR` em memória e fez a mesma asserção falhar por divergência na publicação. `core/tests/test_medida_turno_do_par.py:39–47,655–662`.
- **Recibo c21 `608330adc`.** O RED mostrou uma terceira entrada, `scripts/folha_c20_custo_e_diff.py::medir_com_rollback`, entre `main` e `medir_frota`. O teste passou com as três entradas em memória e falhou ao remover cada uma delas isoladamente. O lançador `.sh` não entra na varredura de arquivos Python. `608330adc:app/scripts/folha_c20_custo_e_diff.py:271`, `608330adc:app/core/tests/test_medida_turno_do_par.py:444,625–631`, `core/medida_turno_do_par.py:238–243`.
- **Ruff.** O arquivo editado passou com a versão local `0.17.4`. A versão fixada `0.16.4` ficou [nao verificado]. `requirements.txt:34`, `ruff.toml:4–6`. [nao verificado]

```text
LEI-AKITA: origem=scripts/folha_c20_custo_e_diff.py::main+medir_frota, testemunha=core/tests/test_medida_turno_do_par.py, RED=test_a_classificar_publicado_sem_entrar_como_criterio_amplo, quem-mais-le=core/medida_turno_do_par.py::censo, juizes novos=0, padrao=n/a (medida)
OBRA: FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO
```

## 10/12 18:05 · sessao c8e0d0aba7c9 · - · - · origem=Ronald (tmux)

**Classificação (b), com divergência latente na MAIN.** O teste fixa Londrina, 10/12/2026 e jornada 08h–17h, mas cria o chamado por ORM depois da célula `trabalha=True`. A criação aciona o `post_save` síncrono, que chama `julgar_celula`. O cartório lê `localdate()` e `now()`, pula futuro e, no próprio dia, espera as 17h locais. Os carimbos dos hashes se distribuem exatamente pelos dois lados desse limite. O instante de execução do teste e a ata de cada rodada estão [nao verificado]. `16850fd53`, `1bed50241`, `3a19d37ec`, `608330adc`, `e2111b99b`, `6cac8e3a6`. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35–44,68–79,94–105`, `app/chamados/signals.py:195–196,222–230`, `app/ponto/services/cartorio.py:2225–2252` (FOLHA +2), `app/escala/servico_jornada.py:79–101`, `app/config/settings/base.py:94–96`.

**A linha que preserva `aberto`** é `return not _f` em `app/chamados/models.py:1368`, introduzida por `bdfad18fe7`. O commit `7f69762793` ligou esse coletor ao fechamento do sistema, introduziu a recusa em `app/chamados/models.py:838` e pôs a consulta de feriado depois do retorno da célula em `app/chamados/models.py:1369–1373`. Antes do teto, sem ata, `_celula_furada` devolve `None` e a consulta chega a `espurios`. Depois do teto, a grade lê `trabalha=True`, o cartório pode lavrar lâmpadas apagadas, `_celula_furada` devolve `True`, e o gate de `reconciliar` recusa antes do escritor. `app/escala/models.py:1105–1107`, `app/escala/utils.py:1739–1742,1945–1949`, `app/ponto/services/cartorio.py:709–710,740–744,764–767,1384,1431–1437,1456–1459`, `app/chamados/juizes.py:559–575` (PAR −5), `app/chamados/models.py:680–683,711–712,805–806,835–838,1366–1373`, `app/chamados/services/feriado_reavaliar.py:52–53`.

**Ancestralidade.** `git merge-base --octopus` das três vermelhas e da verde dá `91c8ff302`, ancestral de `16850fd53` e descendente de `7f69762793`. `16850fd53` é foto do segundo pai de `1bed50241`, `83c7e0991`; o diff `16850fd53..3a19d37ec` tem só documentação e `app/r.md`. Os únicos caminhos no diff de todas as vermelhas contra DIA são `app/docs/BACKLOG.md`, `app/docs/PROMPTS.md`, `app/docs/RELATO.md` e a remoção de `app/r.md`. Confirmação documental do pouso e de que o único vermelho certificado em DIA era Fatia2 em `app/docs/RELATO.md:1190,1222–1223,1232`. A identidade das funções determinantes foi conferida por AST nos seis hashes. FOLHA altera `reavaliar_dias`, preservando a passagem do chamado único, e PAR altera o fallback de data depois da leitura ISO. `app/chamados/services/feriado_reavaliar.py:69–90` e `608330adc` no mesmo arquivo até :98, `app/chamados/juizes.py:116–143` e `6cac8e3a6` no mesmo arquivo :114–141.

**Escritores:** fixture abre em `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:70–73`, cartório grava a ata via `app/ponto/services/cartorio.py:1431–1459` e `app/ponto/portas/celula.py:1373–1394`, status em `app/chamados/models.py:242,683`. **Leitores:** `app/chamados/juizes.py:90–126,469–491,559–575`, `app/ponto/precedencia.py:330–341,347–383`, `app/chamados/services/feriado_reavaliar.py:24–40`. **Decisões:** `espurios` encontra feriado pela faixa, `premissa_regularizada` devolve pela ata antes do fallback, e o gate mantém o status de abertura. Se a divergência for tratada em obra própria, o sítio é a composição em `app/chamados/models.py:1366–1373`. **Perguntas de lei:** nenhuma para este censo, cujo contrato já está expresso no teste em `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:94–105`.

## 10/12 18:05 · sessao f342877f4ef1 · - · - · origem=Ronald (tmux)

- As três árvores vermelhas têm `91c8ff3028a60213dee03591186e84377dcd48fd` como `merge-base --octopus`. Incluir `16850fd53` dá a mesma base. A interseção dos três diffs contra `16850fd53` contém só `app/docs/BACKLOG.md`, `app/docs/PROMPTS.md`, `app/docs/RELATO.md` e a remoção de `app/r.md`. `16850fd53` é uma foto sobre `83c7e0991`, segundo pai de `1bed50241`. `3a19d37ec` descende diretamente desse merge. As duas comparações até a MAIN só mudam documentação. Git `merge-base`, `log --no-walk` e `diff --name-status` dos hashes citados. [app/docs/RELATO.md:1217](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/docs/RELATO.md:1217)
- O teste fixa 10/12/2026 e jornada 08:00–17:00. Criar o chamado dispara o Cartório, que usa data local e hora real. Antes de 17h naquela data, ele sai sem lavrar a célula. A partir de 17h, ele pode lavrar a ata de trabalho com lâmpadas apagadas. O julgamento do feriado continua recebendo a data fixa e reconhece o feriado municipal. `fd65df6d8b` introduziu a fixture, `b5f4cf2e48` introduziu a chamada do signal e `1d72072cd2` introduziu a comparação de hora. [app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35), [app/chamados/signals.py:230](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/chamados/signals.py:230), [app/ponto/services/cartorio.py:2251](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/services/cartorio.py:2251), [app/ponto/precedencia.py:376](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/precedencia.py:376)
- A linha que conserva o `aberto` inicial é `return not _f` em `app/chamados/models.py:1368` nos seis hashes. `_celula_furada` retorna `True` com lâmpada apagada, então o coletor sai com `False` antes de ouvir o juiz do feriado. Sem ata, `_celula_furada` retorna `None` e o coletor alcança `espurios`. `bdfad18fe7` introduziu a linha. `7f69762793` introduziu o conflito no fechamento por sistema ao conectar o gate ao `reconciliar` e consultar `espurios` só depois desse retorno. [app/chamados/juizes.py:571](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/chamados/juizes.py:571), [app/chamados/models.py:1368](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/chamados/models.py:1368), [app/chamados/models.py:805](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/chamados/models.py:805)
- **(b)** explica a diferença entre as rodadas. O código compartilhado também expõe **(a)**, com sítio para obra própria no coletor da premissa em `app/chamados/models.py:1366–1373`. A hora efetiva do método em cada suíte, uma execução isolada da MAIN e efeitos em produção ficam [nao verificado].

## 10/12 18:05 · sessao a594b72f1ce3 · - · - · origem=Ronald (tmux)

**(b) Relógio solto no teste, expondo (a) uma divergência já presente na MAIN.** O teste fixa o feriado em 10/12/2026 e a escala das 08h às 17h. Cria a célula `trabalha=True` antes do chamado. Ao nascer, o chamado aciona o cartório sincronamente. O cartório pula o dia futuro e, no próprio dia, a célula de trabalho antes do fim do turno. Às 17h no fuso configurado `America/Sao_Paulo`, esse bloqueio termina. O instante efetivo de cada execução é [nao verificado]. `3a19d37ec`, `1bed50241`, `16850fd53`, `608330adc`, `e2111b99b`, `6cac8e3a6`. [Fixture](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35), [signal](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/chamados/signals.py:222), [cartório](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/services/cartorio.py:2230), [fuso](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/config/settings/base.py:94).

O juiz do dia inclui o feriado, e `espurios` seleciona o chamado. O cartório, por sua vez, lavra a ata da célula de trabalho sem batidas com lâmpadas apagadas. O campo `ata['precedencia']` recebe o resultado de feriado depois, enquanto `_celula_furada` lê `ata.tipo_dia` e as lâmpadas. Sem ata, devolve `None` e o coletor consulta `espurios`. Com lâmpada apagada, devolve `True` e `premissa_regularizada` sai em `app/chamados/models.py:1368` com `False`, antes de consultar o feriado. `models.py:838` recusa o fecho, `:680-683` pula a gravação e o chamado conserva o `aberto` de `teste:72`. [Juiz do dia](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/precedencia.py:376), [seleção](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/chamados/services/feriado_reavaliar.py:34), [lavra](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/services/cartorio.py:1431), [precedência gravada](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/portas/celula.py:1397), [leitor da ata](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/chamados/juizes.py:571), [retorno](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/chamados/models.py:1366).

`bdfad18fe7fc299c5664af8a5d9a3a1e14a35a3e` introduziu o retorno antecipado. `7f69762793e226761f2c591119ceecd2b4221da2` ligou a ordem ao `reconciliar()` e pôs a consulta ao feriado abaixo dele. Ambos são ancestrais dos seis hashes. O sítio da obra própria é a leitura da premissa do fechamento em `app/chamados/models.py:1366-1373`, ligada ao gate em `:805-806`. [Coletor](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/chamados/models.py:1366), [gate](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/chamados/models.py:805).

A interseção dos commits alcançáveis nas três obras e ausentes em `16850fd53` é vazia. O `merge-base --octopus` das três, com ou sem `16850fd53`, é `91c8ff3028a60213dee03591186e84377dcd48fd`. A consulta Git foi somente leitura. O anexo comprova apenas a asserção de status em `teste:105`. A execução em cada árvore, o estado intermediário da ata e o impacto em produção são [nao verificado]. [Asserção](/home/ronald/codex_ws/3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:105).

## 10/12 18:04 · sessao cc84f1a38095 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

Implementei o R1 independente. O comando calcula a jornada com batidas cruas, cadastro e regra escrita, depois compara o resultado com o realizado publicado no espelho. A saída lista divergências e registra `lei falta` por motivo, sem valor pontual para a parcela indefinida. [Leitura dos dados](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/oraculo_r1_dados.py:140) · [Comando](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/management/commands/e6_oraculo.py:318) [nao verificado]

- **RED na base:** 15 testes, 22 falhas de asserção, `rc=1`. **Na candidata:** 15 testes passaram, `rc=0`. Ruff na árvore inteira passou, `rc=0`. [Resultados](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:18) [nao verificado]
- **Mutantes:** os 20 falharam por asserção, `rc=1`. Um introduziu um import tardio do espelho com alias e acionou o selo AST. Outro esvaziou as janelas fixas faltantes e derrubou os gabaritos de 480, 300 e 510 minutos. [Tabela de mutantes](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:35)
- **[nao verificado]** Suíte Django real e recontagem dos 43 dias em produção. Os nove módulos vizinhos pararam na importação de `django.test`. O `r.md` registra a matriz histórica, as contagens locais de `lei falta` e a mensagem de commit com `LEI-AKITA` e `OBRA`. [Limites da execução](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:31) · [Matriz e mensagem](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:60) [nao verificado]

## 10/12 18:04 · sessao b7928e4fcf45 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

Integrei a ATELA c26 na cópia de trabalho, sem commit. O repasse usa `dia_do_turno_da_batida` para a batida de origem e grava `origem_marco='batida_sem_par'` quando a ata sustenta a cobrança. A grade preserva as ocorrências repetidas, e a prova de `hi/hf` lê a lâmpada lavrada. [Resolução e conferência em r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-175353/app/r.md:3) [nao verificado]

**Verificação local:** 132 testes pedidos e 199 adicionais passaram sem banco. O Ruff passou nos 67 arquivos Python do diff final. [Contagens em r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-175353/app/r.md:16) [nao verificado]

**RED-CERTO:** cinco mutantes falharam por asserção. Eles usaram o dia civil no repasse, omitiram a origem `batida_sem_par`, leram a ponta pela posição da ata, deixaram batidas retratadas entrarem no dedup ou enviaram ocorrências repetidas para a primeira coluna. [Mutantes e motivos do RED](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-175353/app/r.md:38)

**[nao verificado]** Os dois testes ORM, a migração e os dados de produção. A certificação e os demais mutantes ficam com o Code e o Opus. [Limites da verificação](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-175353/app/r.md:50) [nao verificado]

## 10/12 18:03 · sessao 36ba0ead5401 · TOLERANCIA-SEM-LEITOR · construtor · origem=Code

**PAREI na L-093.** No dia misto, a cópia apura 4 min de HE, mas o teto vigente reduz o atraso de 8 para 4 min. O RED continua exigindo **8 min de atraso e 4 min de HE**. O ajuste desse teto depende de aval específico. [RED do dia misto](/home/ronald/wt-codex-tolerancia-sem-leitor-174316/app/ponto/tests/test_tolerancia_pelo_cadastro.py:82) · [Teto da L-093](/home/ronald/wt-codex-tolerancia-sem-leitor-174316/app/ponto/motor_calculo_v2.py:1322)

A cópia tem uma porta única de tolerância do sindicato por dia da jornada, com piso 5/10 para cadastro vazio. Os casos principais passaram de **0/0 para 9/9 min de atraso e saída antecipada** e de **0 para 15 min de HE50 no semanal**. [Porta do cadastro](/home/ronald/wt-codex-tolerancia-sem-leitor-174316/app/core/regua_cct.py:401) · [Casos principais](/home/ronald/wt-codex-tolerancia-sem-leitor-174316/app/ponto/tests/test_tolerancia_pelo_cadastro.py:68)

- **Verificação local:** 44 de 45 testes passaram. Ruff passou. Cada um dos cinco mutantes isolados falhou por asserção, com `rc 1`. A suíte Django completa está **[nao verificado]**. [Resultados e mutantes](/home/ronald/wt-codex-tolerancia-sem-leitor-174316/app/r.md:7) [nao verificado]
- **Juliani:** o aval registra 5/10 pela tela. O valor efetivo atual está **[nao verificado]**. [Aval](/home/ronald/wt-codex-tolerancia-sem-leitor-174316/app/docs/PROMPTS.md:3635)
- O `r.md` reúne o censo, a tabela de REDs, a receita do DIFF da competência 11 para 8069 e HE e a mensagem de commit proposta. O alcance histórico da regra de dinheiro em fato novo segue pendente. [Relatório da volta](/home/ronald/wt-codex-tolerancia-sem-leitor-174316/app/r.md) [nao verificado]

## 10/12 18:01 · sessao d9c50220b9f2 · PAR-PELO-TURNO · censo · origem=Code

RESUMO: achado | proximo: conferir as leituras residuais de data civil no diff contra 3a19d37ec | onde: app/ponto/motor_calculo_v2.py:3149
leis lidas: app/docs/LEIS.md:76,79–80,83,100,111,113,115–119,153 · app/docs/CORTES.md:645,654,658,665 · app/docs/PROMPTS.md:2852,3028,3612,3618,3622

A linha da PAR nesta cópia é `app/docs/BACKLOG.md:2141`. A linha `app/docs/BACKLOG.md:2150` é [nome]-FERIADO-PELA-TELA. A cópia veio sem metadados Git. Merge-base, identidade Git da HEAD e lista exata de hunks desde `3a19d37ec` [nao verificado]. Os quatro avais de 10/12 foram lidos no anexo fornecido. A localização deles na árvore [nao verificado]. `app/docs/PROMPTS.md:3628` encerra o registro disponível em 07/12.

### Mapa curto da cópia

- **Pareamento e C9.** O pareador fecha pelas batidas e pelo dia julgado. Acima do previsto + 4 h, um par válido pode receber C9, sujeito à L-084. O envelope de 26 h continua separando as pontas. O motor leva o carimbo do juiz para a apuração de HE. `app/ponto/turnos.py:61,200–211,352–380,1479–1509` · `app/ponto/motor_calculo_v2.py:2717–2725`.
- **Cauda e pontualidade.** O motor publica o dia resolvido do par para a janela e a pontualidade. Na cauda tratada pelo 12x36 e pelo Comercial, a saída efetiva conserva a batida e a base da HE para no marco. A guarda suprime a repetição do relato para o mesmo marco. O banco Comercial soma o par integral na virada com marco antes da meia-noite. `app/ponto/motor_calculo_v2.py:1717–1736,1936–1958,1976–1984,2305–2317,2434–2445,2717–2725,3035–3045,3521–3526,3640–3645`.
- **Gestão de HE.** A tela mostra a conferência C9 da lavra do teto e a pendência da janela do retrato de HE. O teste da cauda inteira em dia de dobra exige 40 min trabalhados, 0 HE e 40 min pendentes na competência. `app/ponto/views.py:962–978` · `app/templates/ponto/gestao_he.html:42–60` · `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:482–505`.
- **Achado de implementação.** O 12x36 recebe `dia_jornada` e o usa para feriado, mas o limite da HE comum passa a entrada efetiva a `_jornada_do_dia`, que consulta sua data civil. A intrajornada também tem chamadas por instante no 12x36, no Partido e no Comercial. São leituras residuais sob a decisão do dia do juiz. Efeito em rubricas ou em produção [nao verificado]. `app/ponto/motor_calculo_v2.py:1401,1447,2089,3077,3108–3109,3149–3155,3289,3552`.

escritores:

- **Par e vão bruto.** `parear_turnos` escolhe as pontas. `_mk` instancia `Turno`, atribui `data_turno`, mede o vão entre as pontas e chama `_c9_do_par`, que decide o sinal. `recompute_turnos` grava a geometria em `TurnoMaterializado`. `app/ponto/turnos.py:200–211,352–380,1222,1540–1559` · `app/ponto/nucleo.py:40–63`.
- **Par de cálculo.** `periodos_de_turnos` projeta pontas e intervalos. `_periodos_pelo_marco` pode substituir a projeção pelas pontas julgadas da ata, com uma guarda que preserva o par C9. `MotorBase.calcular_mes` publica o dia final por período após herança e virada. `app/ponto/adaptador_motor.py:61–82` · `app/ponto/motor_calculo_v2.py:626–668,736–743,2634–2670,2717–2725`.
- **Projeções de C9.** O motor copia o sinal para `PeriodoCalculo`. O fechamento o republica nos períodos normais e de folga trabalhada. `teto_na_lista.lavrar` grava o retrato de conferência derivado dos turnos julgados. `app/ponto/motor_calculo_v2.py:2720–2724` · `app/ponto/services/fechamento.py:419–422` · `app/ponto/turnos.py:244–257` · `app/ponto/services/teto_na_lista.py:51–69,91–98`.
- **Duração e pendência.** `realizado_dos_turnos` mede o realizado por dia do turno. 12x36, Partido e Comercial escrevem `minutos_trabalhados` do período. O motor grava a base de HE e credita a parte fechada do dia aberto. A saída fora da janela alimenta o relato, cuja pendência chega ao retrato lavrado. `app/ponto/turnos.py:739–803` · `app/ponto/motor_calculo_v2.py:1945–1958,1987–2003,2829–2836,3094,3208,3562–3563` · `app/ponto/services/he_pendente_lavrado.py:74–107,236–255`.

leitores:

- **Motor e calculador.** A guarda da ata lê C9 pelo índice do juiz. O 12x36 recebe o sinal por argumento, inclusive no caminho reutilizado pelo Plantão. O Partido o lê na apuração diária e semanal. O Comercial o lê por par e no agregado diário. O calculador consome o carimbo em segmentos, HE, dobra e folga trabalhada. Motor e Gestão chegam ao mesmo pareador com alimentações diferentes de ata. A equivalência dos pares nas duas entradas [nao verificado]. `app/ponto/motor_calculo_v2.py:626–629,736–743,977–992,3122–3127,3375–3387,3456–3474,3571–3595,3657–3679,3864–3879` · `app/ponto/calculador/alimentacao.py:90–102,175–182,416,558–564` · `app/ponto/calculador/regras.py:402–427` · `app/ponto/turnos.py:1574–1592,1946–1950,1994–2006`.
- **Gestão de HE.** `conferencias_c9` lê a lavra do teto. A lista de pendências lê o retrato de `he_pendente`, alimentado pelo espelho. `app/ponto/services/gestao_he.py:69–96` · `app/ponto/services/he_pendente_lavrado.py:74–107,311–317` · `app/ponto/views.py:923–978`.
- **Ata e espelho.** A grade da ata lê `turnos_do_colab` pelo dia julgado. O espelho lê o dia do período e da batida, combina o recorte da janela com o relato do motor e apresenta o valor lavrado em `DiaPago`. `app/escala/utils.py:1691–1717,1822–1824` · `app/ponto/services/espelho.py:347–352,449–454,467–475,617–622,728–749,823–831`.
- **DiaPago.** O fechamento passa períodos e `dia_da_jornada`. A lavra soma trabalhado, HE e indenização por dia e persiste as rubricas. A versão `oraculo` usa os insumos do calculador e a mesma porta de lavra. `app/ponto/services/fechamento.py:1427–1445,1471–1511` · `app/ponto/services/dia_pago.py:126–132,197–210,377–395`.
- **Chamados.** Completude, virada e emissão de órfã leem a geometria do juiz. O reconciliador lê `TurnoMaterializado`. A fila por causa também consulta diretamente o pareador para marcar dias com turno. `app/chamados/juizes.py:437–461,2382–2412` · `app/chamados/services/disputa_emissao.py:721–732,790–798` · `app/chamados/reconciliador.py:83–115,140–155` · `app/chamados/services/fila_por_causa.py:186–200`.

### Leis herdadas e padrão

- **Geometria.** O V6 mantém antecipação e prorrogação na jornada, os separadores por classe e o envelope de 26 h. O teto previsto + 4 h passa a sinalizar C9. A L-025 delimita as batidas apuráveis, a L-087 dá à ata o papel da batida e a L-115 permite a saída posicional depois de pausa fechada. A L-085 fixa o dia de início, inclusive na virada. O corte RAMO2-LEI-A registra a herança no feriado com vão inferior a 6 h. `app/docs/PROMPTS.md:2852` · `app/docs/LEIS.md:76,117,119,153` · `app/docs/CORTES.md:658,665`.
- **Rubricas.** L-084 exige as duas pontas distantes para recusar o cadastro. L-093 limita a soma dos descontos de pontualidade. L-097 emendada separa trabalhado e noturno da HE pendente e ancora a janela no dia do turno. C9 em feriado segue para conferência com 0 HE automática. L-031 dá ao cadastro a decisão sobre indenização. L-095 dá à lavra a autoridade sobre o valor do dia. `app/docs/LEIS.md:79,111,113,115–118` · `app/docs/CORTES.md:654` · `app/docs/PROMPTS.md:3612,3618,3622`.
- **Padrão nomeado:** *single source of truth / um juiz por pergunta*, com *juiz único / escritor único* para o carimbo C9. `app/docs/PLANO-PADROES.md:49,55–58` · `app/docs/GLOSSARIO.md:12` · `app/ponto/turnos.py:200–211,352–380`.

decisoes:

- **DOIS-BANG-V3-1012-1520**, anexo 15:18. “Substitui DOIS-BANG-V2 [...] inteiro”. Na PAR, C9 vem do juiz em todos os leitores. A cauda que vira entra inteira no trabalhado, com 0 HE automática e pendência inclusive em dia de dobra. Em dia sem C9, `trab_por_dia` deve reproduzir a base de referência. O caso 20:00–00:04 exige 244 min de banco e tem 235 min de base de HE. Para INTERVALO, o hunk 600×540 do Partido vai para fatia própria. Veto da guarda exige 0 HE e 0 indenização. O verificador confere o resultado. `app/docs/LEIS.md:79,115,117` · `app/ponto/tests/test_motor_he_c9.py:196–219` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:266–268,294–306`.
- **RESPOSTAS-1012-1537**, anexo 15:36. “`! PAR :3086/:3103 e INTERVALO Comercial :3685/:3724 so para o resultado do V3`”. São referências do aval. O hunk Partido `:3420` segue na fatia 600×540. O mesmo aval condiciona B3 DIA ao APROVA citado ou a novo final e retém o merge da CUSTO até o opus final. Estado desses portões [nao verificado].
- **LEI-DO-DIA-NO-COMBOIO-1012-1638**, anexo 16:38. “`! [...] em qualquer linha do motor que le o dia do turno pela data civil`”. Cobre janela e pontualidade do B-I28. O critério é base vazia no segundo par, 0 HE e um único relato de 4 min. A decisão sobre os recibos pertence à obra de verificação citada no anexo. Estado dos recibos [nao verificado]. `app/docs/LEIS.md:115,117` · `app/docs/CORTES.md:654,665` · `app/ponto/tests/test_o280_bateria_da_lei.py:5150–5164`.
- **LEI-DO-C9-NO-COMBOIO-1012-1657**, anexo 16:56. “`C9 vem do juiz do turno`” e o `!` alcança qualquer leitor do motor que tire o sinal de outra fonte. Cobre ata, 12x36, Partido, Comercial e a guarda da cauda que deve eliminar o segundo relato bruto de 43 min, com atualização do selo. Fora da lei do dia e da lei do C9, o aval pede `!` com linha e motivo. `app/docs/PROMPTS.md:3618,3622` · `app/ponto/motor_calculo_v2.py:736–743,1945–1958,3122,3375–3387,3571–3595` · `app/ponto/tests/test_selo_par_pelo_turno_escopo_e_camada.py:10–43,46–74`.

**Fechamento do censo.** Os testes citados documentam as asserções de aceite. Execução, paridade com a base e efeitos em produção [nao verificado]. O contrato responde às questões de lei do escopo. O achado é de implementação da regra já decidida. `app/docs/PROMPTS.md:3028` · `app/docs/LEIS.md:117` · `app/ponto/motor_calculo_v2.py:3149`.

perguntas de lei:

## 10/12 17:59 · sessao aa14b19bb333 · - · - · origem=Ronald (tmux)

A linha da obra nesta cópia é `app/docs/BACKLOG.md:2141`. `app/docs/BACKLOG.md:2150` é [nome]-FERIADO-PELA-TELA. Os quatro avais de 10/12 são verificáveis pelo anexo fornecido, com localização na árvore [nao verificado]. `app/docs/PROMPTS.md:3628` encerra o arquivo em 07/12.

As leis herdadas são L-025 `app/docs/LEIS.md:76`, L-031 `app/docs/LEIS.md:79`, L-093 `app/docs/LEIS.md:111`, L-097 emendada `app/docs/LEIS.md:115`, L-084 `app/docs/LEIS.md:116`, L-085 `app/docs/LEIS.md:117` e L-087 `app/docs/LEIS.md:119`. `app/docs/PROMPTS.md:2852` fixa o contrato histórico V6, com separadores por classe, teto previsto + 4 h convertido em C9 e envelope de 26 h. `app/docs/CORTES.md:654` ancora a janela no dia do turno e `app/docs/CORTES.md:658` registra a herança do feriado. `app/docs/PROMPTS.md:3612` explicita trabalhado e noturno integrais, pendência e zero HE automática da cauda. `app/docs/PROMPTS.md:3618` e `app/docs/PROMPTS.md:3622` aplicam a conferência de C9 também em feriado. O padrão nomeado é *single source of truth / um juiz por pergunta*. `app/docs/PLANO-PADROES.md:49`, `app/docs/PLANO-PADROES.md:55`.

O anexo resolve as questões de lei no escopo. A consulta de previsto do 12x36 ainda oferece um achado de implementação. `Motor12x36` passa a entrada efetiva a `_jornada_do_dia` e a chamada usa `.date()` mesmo quando a apuração recebeu `dia_jornada`. `app/ponto/motor_calculo_v2.py:3149`, `app/ponto/motor_calculo_v2.py:1447`, `app/ponto/motor_calculo_v2.py:1401`. A intrajornada também tem chamadas por instante nesses ramos. `app/ponto/motor_calculo_v2.py:3077`, `app/ponto/motor_calculo_v2.py:3289`, `app/ponto/motor_calculo_v2.py:3552`, `app/ponto/motor_calculo_v2.py:2089`. Impacto medido [nao verificado].

Os resultados exigidos estão escritos como asserções nos casos col1010 e DiaPago (`app/ponto/tests/test_ramo2b_turno_que_cruza.py:266`, `app/ponto/tests/test_ramo2b_turno_que_cruza.py:294`), cauda em dobra (`app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:482`), banco de 244 min (`app/ponto/tests/test_motor_he_c9.py:196`) e B-I28 (`app/ponto/tests/test_o280_bateria_da_lei.py:5150`). Resultado de execução [nao verificado].

## 10/12 17:53 · sessao 08c61dafac5d · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

A volta c25 faz o lastro, o carimbo `sem_par` e a leitura nominal de `hi`/`hf` consultarem a mesma lâmpada lavrada que o cartório lê. A prova nominal de plantio usa a lâmpada selecionada e a conversão de instante existente, inclusive na virada do dia. [lastro.py:165](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:165) · [juizes.py:1066](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1066) · [juizes.py:1547](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1547) · [juiz_batida.py:125](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/juiz_batida.py:125) · [cartorio.py:916](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:916)

### RED-CERTO

Na base `09785e07d`, a ata com as lâmpadas fora da ordem esperada reproduziu a divergência nas duas pontas. O carimbo e `insumos_da_ata` deram `True`, e o lastro deu `None`. Os quatro testes novos produziram cinco falhas de asserção na base e passaram após a cura. [test_atela_pergunta_sem_par.py:473](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par.py:473)

| Mutante em memória | Asserção que falhou |
|---|---|
| **M1** restaurou a busca por posição em `_lastro_da_ponta`. | `None is not True` para `hi` e `hf`. [teste:497](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par.py:497) | [nao verificado]
| **M2** restaurou `periodos_do_dia(conferir_tipo_nominal=True)` no carimbo `sem_par`. | `None is not True` para a resposta compatível com a luz. [teste:505](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par.py:505) | [nao verificado]
| **M3** restaurou o mapeamento nominal que guarda a última lâmpada por `(hora, tipo)`. | `True is not False` quando a volta da pausa acesa tem a mesma hora da entrada apagada. [teste:517](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par.py:517) | [nao verificado]
| **M4** restaurou a leitura por posição apenas na prova nominal de plantio. | `unexpectedly None` onde a saída lavrada deveria fornecer o instante em D+1. [teste:530](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par.py:530) | [nao verificado]

### Quem mais lê

- **`marcos_acesos`** passa de `None` a `True` ou `False` quando a ponta fora de posição tem estado lavrado. Sem lâmpada identificável, devolve `None` antes e depois. O marcador `batida_sem_par` correspondente continua dando `False`. Leem esse resultado o fecho por evento, o cartório, o sinal de nascimento do chamado e o gate de reconciliação. A consulta diária também o leva à entrada sincronizada, à detecção de ausências e ao vigia. `True` permite avançar aos demais critérios de fecho. [lastro.py:165](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:165) · [lastro.py:197](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:197) · [lastro.py:482](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:482) · [lastro.py:517](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:517) · [cartorio.py:1133](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:1133) · [cartorio.py:1714](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:1714) · [cartorio.py:1854](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:1854) · [signals.py:220](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/signals.py:220) · [models.py:1355](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/models.py:1355) · [entrada_sincronizada.py:31](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/entrada_sincronizada.py:31) · [detectar_ausencias.py:407](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/management/commands/detectar_ausencias.py:407)
- **`julgar` e `_texto_da_nota`** são os outros dois chamadores diretos do lastro da ponta. No inventário, uma ponta fora de posição sai de `sem_marco` para `furo_real` se apagada, ou segue para a apuração de lastro se acesa. Sem lâmpada, fica em `sem_marco` antes e depois. A nota passa a citar a hora, dispensa ou isenção da lâmpada localizada. Sem lâmpada, a chamada direta conserva o texto genérico, e a publicação exige `True` no fecho. [lastro.py:326](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:326) · [lastro.py:401](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:401) · [lastro.py:482](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:482)
- **Carimbo `sem_par`.** `_pergunta_viva_calc` pode encerrar a pergunta respondida quando a luz lavrada concorda com a resposta e o dia atende ao critério existente. Sem lâmpada ou sem `acesa`, o cotejo dá `None` antes e depois. A pergunta `sem_par` continua devolvendo `None` quando consultada como prova de plantio. [juizes.py:1057](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1057) · [juizes.py:1547](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1547) · [juizes.py:1582](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1582) · [juizes.py:1644](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1644)
- **Leitura nominal antes coberta por `_lamps`.** Sem lâmpada da ponta, devolve `None` antes e depois quando o par nominal está ausente. Se a lâmpada legada existe sem `acesa`, a leitura passa de `False` a `None`, sem instante de prova. Em caso de horário e tipo compartilhados, a contagem de ocorrências impede que a pausa responda pela ponta. Os consumidores do estado são a pergunta viva, a ressurreição, a rejunção, as guardas de materialização e o encerramento por fato. A prova de plantio ainda exige uma batida vinculada de mesmo tipo e instante. `_lamps` ficou restrito às pausas. [marcos.py:20](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/marcos.py:20) · [juizes.py:1066](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1066) · [juizes.py:1092](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1092) · [juizes.py:852](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:852) · [juizes.py:1660](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1660) · [models.py:1580](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/models.py:1580) · [rejuncao.py:147](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/rejuncao.py:147) · [materializacao.py:279](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/services/materializacao.py:279) · [materializacao.py:1595](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/services/materializacao.py:1595) · [reconciliador.py:1287](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/reconciliador.py:1287) · [encerrar_perguntas_com_fato.py:44](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/management/commands/encerrar_perguntas_com_fato.py:44)

**Possível fatia do escritor.** O teste legado contém `hf=15:00` no DNA e `tipo='E'` na lâmpada nominal daquele horário. O leitor exige `S` e devolve `None` para essa ponta. A presença desse erro nominal em ata real de produção fica [nao verificado]. [test_atela_pergunta_sem_par.py:665](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par.py:665) · [cartorio.py:917](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:917) [nao verificado]

**Validação local.** O recorte dirigido passou com **117 testes sem banco**. O ampliado executou 666 testes, com zero falhas de asserção, quatro pulados e 40 erros de importação do Django, reproduzidos nos mesmos módulos contra a base. O Ruff 0.17.4 passou nos quatro arquivos tocados. ORM, suíte integral e certificação pelo Code e pelo opus ficam [nao verificado]. [test_os6_lastro_sem_banco.py:22](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_os6_lastro_sem_banco.py:22) · [test_atela_pergunta_sem_par_orm.py:5](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:5) · [requirements.txt:13](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/requirements.txt:13) · [ruff.toml:4](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ruff.toml:4) · [LEIS.md:147](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/docs/LEIS.md:147) [nao verificado]

### Mensagem de commit [nao verificado]

O termo `single source of truth` consta no [PLANO-PADROES.md:55](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/docs/PLANO-PADROES.md:55).

```text
ATELA c25: ler a lâmpada lavrada das pontas hi/hf

Lastro, carimbo sem par e leitura nominal usam a ocorrência da ata
lida pelo cartório. A prova nominal reutiliza a conversão do instante
da luz e preserva a virada do dia.

LEI-AKITA: origem=L-061/DESENHO-ATELA-1012-1742, testemunha=lampada lavrada (marcos.lampada_da_ponta), RED=ata desalinhada diverge entre carimbo e lastro em 09785e07d, quem-mais-le=marcos_acesos/julgar/_texto_da_nota/C6/fato_do_marco_no_espelho, juizes novos=0, padrao=single source of truth
OBRA: ATELA-PERGUNTA-PROPRIA-SEM-PAR
```

## 10/12 17:49 · sessao ed7d71aed80b · - · - · origem=Ronald (tmux)

- O comando pode manter os helpers legados para seus leitores e chamar o novo cálculo antes de observar o espelho. `pautas_discordantes` usa `.horas`, `.fase()`, `.cxr()` e `.dono()`, e os censos usam `.dono()`. [pautas_discordantes.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/management/commands/pautas_discordantes.py:85) [cadastro_realidade.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/escala/services/cadastro_realidade.py:1225)
- A publicação precisa do carimbo de versão. O novo comparador deve acusar a alteração no realizado mesmo com carimbo de janela e publicar `lei falta: realizado x pago` quando só houver pago. [PROMPTS.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/docs/PROMPTS.md:3609) [espelho.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/services/espelho.py:437)
- `padrao=selo` é termo aceito. Os 43 dias históricos têm distribuição 17/11/3/12. Contagens por motivo de `lei falta` nessa população ficam [nao verificado]. [PLANO-PADROES.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/docs/PLANO-PADROES.md:53) [GRADE-MESTRA.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/docs/GRADE-MESTRA.md:303)
- Localizei o Ruff 0.17.4 em cache para execução offline e informei ao construtor o caminho. Django real não foi localizado. A configuração de CI aponta para PostgreSQL e cria diretórios temporários, de modo que a suíte Django fica [nao verificado]. [ci.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/config/settings/ci.py:8) [nao verificado]

## 10/12 17:48 · sessao 68c83651ec7d · - · - · origem=Ronald (tmux)

O carregador pode projetar as identidades e os instantes de `Batida`, converter com `timezone.localtime` e aplicar a retratação pelo fato de origem. A célula prevalece pelo DNA congelado. A geradora só responde dentro da vigência e uma geradora inválida deixa o dia sem vínculo. O fallback aritmético parte do cadastro vigente quando falta célula. `ponto/models.py:25-32`, `ponto/models.py:67-70`, `escala/models.py:1692-1713`, `escala/alimentacao.py:281-298`, `../CLAUDE.md:123-130`.

O DNA do gerador congela modo, jornada e marcos, inclusive a segunda pausa, mas a duração e a flag de indenização históricas exigem evidência adicional. Para o fallback, a foto de `FolgaDia` prevalece sobre a âncora no mês e um override por dia da semana substitui as pausas do template. `ponto/management/commands/gerar_celulas.py:88-113`, `escala/models.py:298-307`, `escala/models.py:1282-1321`.

A aplicação convencional vigente segue o regime da empresa e a precedência da praça. O empate no nível mais específico usa piso legal e gera contador. `colaboradores/models.py:146-157`, `core/models.py:119-125`, `core/regua_cct.py:253-275`.

Django executável e Ruff ficaram [nao verificado]. A relação nominal completa dos 43 e a contagem de `lei falta` em produção permanecem [nao verificado].

## 10/12 17:48 · sessao e4965a7f7a24 · - · - · origem=Ronald (tmux)

- **Madrugada.** L-085 leva a saída ao dia de início. O plantão 19h–07h vale 720 minutos e a folga seguinte vale zero. BUG-145 cobre a entrada faltante com véspera que cruza a meia-noite, sem turno fechado, e marca a mais de 90 minutos do início. O caso O195 preserva os segundos e atribui as marcas da madrugada à véspera. `docs/LEIS.md:117`, `docs/TICKETS.md:1007`, `ponto/tests/test_bateria_lavratura.py:501`, `ponto/tests/test_o195_dia_do_turno_por_envelope.py:113`.
- **Pareamento.** L-087 decide pelo instante contra o marco. L-115 fecha na última marca após pausa fechada. Os gabaritos são 550 e 421 minutos, com 60 de pausa. A entrada solta sem pausa fechada mantém 480 minutos em aberto pelo BUG-144. `docs/LEIS.md:119`, `docs/LEIS.md:153`, `docs/TICKETS.md:1006`, `ponto/tests/test_bateria_lavratura.py:1324`.
- **Vão.** L-084 preserva o trabalhado e sinaliza cadastro quando ambas as pontas distam mais de três horas. O corte V6 desloca o teto previsto+4 h para C9 e preserva os recortes por classe. A cauda 20h–00h04, com marco 23h55, vale 244 minutos, com HE automática zero e pendência na Gestão. A autorização geral do corte 8/14 h permanece [nao verificado]. `docs/LEIS.md:116`, `docs/PROMPTS.md:2852`, `docs/PROMPTS.md:3667`, `ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:101`.
- **Pausa e precisão.** Os casos literais 541/545 e 434 exigem medir pelas pontas no minuto civil e preservar os segundos nas marcas de entrada. O62 distingue duração cadastrada de dia fixo sem janela. O aval de 10/12 inclui o default 60 quando há pausa declarada por duração. `ponto/tests/test_bateria_lavratura.py:77`, `ponto/tests/test_bateria_lavratura.py:158`, `ponto/tests/test_r1_pausa_de_autoridade_mista.py:73`, `ponto/tests/test_realizado_do_dia_autoridade.py:100`, `ponto/tests/test_o62_pausa_sem_marco_no_dia.py:10`, `docs/PROMPTS.md:3651`.
- **Contagem.** A classificação histórica é 17/11/3/12. Os 12 são atribuídos ao col252 e à L-032. A contagem de `lei falta` por classe em produção permanece [nao verificado]. `docs/GRADE-MESTRA.md:303`, `docs/RELATO-ARQUIVO.md:45488`.

## 10/12 17:44 · sessao dc862e33f523 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Entreguei a cura e a mensagem de commit proposta com `LEI-AKITA` e `OBRA` no [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md). [nao verificado]

- **Casos 1 e 2 — integração.** Reproduzi os dois erros em `c98970c44`. Os 10 testes da escala passaram com as fontes da main `3a19d37ec` em memória. O dublê intermitente agora atende ao contrato de `pausas_do_dia`, com os corpos dos testes idênticos aos da main por AST. [Classificação e cura](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:7)
- **Caso 3 — base da main por comparação de código.** O teste e o caminho de reavaliação e fechamento coincidem nas árvores comparadas. A importação do Django bloqueou a execução do teste de feriado e dos demais módulos que dependem dele. O vermelho na main pura fica [nao verificado]. [Evidência do feriado](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:11) [nao verificado]
- **Verificações locais.** Passaram 51 testes C.1, 43 da catraca e 10 do contrato de data, todos com `rc=0`. O Ruff 0.17.4 também passou com `rc=0`. A versão fixada 0.16.4 fica [nao verificado]. [Resultados](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:22) [nao verificado]

**Mutantes.** Retirei isoladamente `pausas_do_dia`, cada um dos dois predicados do motor e `intervalo_indenizavel=True`. Cada remoção deu `rc=1` nos dois casos. Ao retirar a reserva das batidas fixas, os asserts originais falharam com entrada e saída invertidas. A certificação do Code e do opus fica [nao verificado]. [RED e mutantes](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:35)

## 10/12 17:35 · sessao 367138a76135 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

A integração em três vias da main `3a19d37ec` foi aplicada aos arquivos permitidos da cópia. Os quatro conflitos do anexo estão resolvidos. **PEDE !** O merge Git e o commit ficam com a sessão que pode escrever os metadados Git e integrar `.claude/`, `bin/disjuntor.py` e os três selos protegidos. A base da cópia segue em `3b1f4a4e9`, conforme as restrições do brief. [CLAUDE.md:224](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/CLAUDE.md:224) · [test_acorda.sh:764](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/bin/tests/test_acorda.sh:764) · [test_b3_solta_sozinho.sh:13](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/bin/tests/test_b3_solta_sozinho.sh:13) · [test_rc_sem_colher.sh:3](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/bin/tests/test_rc_sem_colher.sh:3)

### Resolução dos conflitos

- **`materializacao.py`** — A main define os pares `(instante, pergunta)` e o dia do turno de cada plantio. A obra mantém K6 antes de F6 e reutiliza o memo da guarda no plantio simples e nas duas metades do intervalo. [materializacao.py:931](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/services/materializacao.py:931) · [materializacao.py:1036](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/services/materializacao.py:1036) · [materializacao.py:1061](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/services/materializacao.py:1061)
- **`test_bug_par_projetado.py`** — O dublê encaminha `data_turno` da main e `memo` da obra. A recusa usa a mensagem da guarda e o teste continua exigindo a reversão do par inteiro. [test_bug_par_projetado.py:724](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/tests/test_bug_par_projetado.py:724) [nao verificado]
- **`test_bug_par_sem_banco.py`** — A fixture da obra conserva a janela e a guarda reais. Os slots da main alimentam o teste que exige K6 primeiro e F6 no plantio. [test_bug_par_sem_banco.py:146](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/tests/test_bug_par_sem_banco.py:146) [nao verificado]
- **`janelas.py`** — A main define os dois dias consultados. A obra define o veto pelo corte da empresa, `GUARDA_COMPETENCIA` e TXT vigente, com memo por competência. [janelas.py:87](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/janelas.py:87) · [fechamento.py:1909](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/services/fechamento.py:1909)

Na revisão dos auto-merges, conferi a testemunha no fio, a âncora do passivo, o dia do evento no escritor de batida e o recálculo na aprovação de justificativas. A main termina em `0078`, portanto a migração da obra fica em `0079`, com a dependência existente. [fio.py:362](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/services/fio.py:362) · [passivo_validado.py:105](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/services/passivo_validado.py:105) · [registro_batida.py:208](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/registro_batida.py:208) · [views.py:1919](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/views.py:1919) · [0079_fechamentomensal_projecao_lavrada.py:5](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py:5)

### Sombra

**PEDE !** A execução cabe à sessão operadora porque usa Docker, o banco lateral e os diretórios de montagem e saída. O lançador arquiva a main pelo hash fixo, prepara `app/logs` e `app/media`, usa a cópia integrada no lado `novo` e mantém a trava nas duas rodadas. Cada sonda grava seu próprio rc. Na simulação, o wrapper voltou zero sem JSON e o lançador gravou `c21.rc=1`. [folha_c21_sessao.sh:56](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c21_sessao.sh:56) · [folha_c21_sessao.sh:66](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c21_sessao.sh:66) · [folha_c21_sessao.sh:98](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c21_sessao.sh:98)

```bash
COPIA=/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708
bash "$COPIA/app/scripts/folha_c21_sessao.sh" \
  /home/ronald/saas-hasner "$COPIA"
```

A sonda exige `sombra_db/sombra`, schema `juliani`. Ela aplica `0079` na mesma transação PostgreSQL da medição e confere que o catálogo ganhou exatamente a coluna e o registro esperados. O rollback desfaz ambos por serem escritas transacionais. No sucesso ele é explícito. Na exceção ele ocorre na saída do `atomic`. A sonda relê o catálogo após a transação, e a sessão compara os catálogos antes e depois por uma conexão independente. `--conferir` exige `diverge=0` no carimbo nas duas pontas. A igualdade do catálogo comprova o retorno ao retrato inicial da sombra. A comparação fresca com o catálogo de prod segue [nao verificado]. [folha_c20_custo_e_diff.py:232](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c20_custo_e_diff.py:232) · [folha_c20_custo_e_diff.py:256](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c20_custo_e_diff.py:256) · [folha_c21_sessao.sh:19](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c21_sessao.sh:19) · [sombra.sh:542](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/bin/sombra.sh:542)

### Testes e RED-CERTO [nao verificado]

A bateria abaixo passou com **198 testes**. A varredura por módulo da obra e da integração teve **722 testes em 57 módulos verdes**. Outros 67 módulos ficaram limitados por Django ou freezegun e três por Node. Ruff 0.17.4 e compilação em memória passaram nos **130 arquivos Python tocados**. [test_folha_online_defasagem.py:5](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_folha_online_defasagem.py:5) · [test_flip_auto.py:1](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_flip_auto.py:1) · [test_smoke_feriado_encerramento.py:125](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/core/tests/test_smoke_feriado_encerramento.py:125) · [ruff.toml:1](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ruff.toml:1) [nao verificado]

```bash
cd /home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  ponto.tests.test_folha_online_defasagem_{c10,c13,c14,c18,c21,c3_sem_banco,c5_sem_banco,c7} \
  ponto.tests.test_cadastro_futuro_{sem_banco,c3} \
  chamados.tests.test_{bug_par_sem_banco,dia_batida_c1,e4c_f8_competencia_guardada_do_dia} \
  ponto.tests.test_{dia_batida_c1,dia_batida_leitores_c4,dia_batida_leitores_c10,justificativa_entrada_c13}
```

- **Overnight.** Restringir o laço ao dia local ou ao dia do turno matou, por asserção, o subcaso em que só a outra competência estava guardada. [test_folha_online_defasagem_c7.py:190](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_folha_online_defasagem_c7.py:190)
- **Snapshot.** Trocar `.values(*campos)` por `.values()` reintroduziu `projecao_lavrada` no retrato comum e matou o teste por diferença no conteúdo. [test_folha_online_defasagem_c21.py:13](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_folha_online_defasagem_c21.py:13) [nao verificado]
- **Migração temporária.** Remover `aplicar_migracao_temporaria()` matou os dois subcasos pela falta da coluna e do registro durante a medição. Remover `transaction.set_rollback(True)` matou o subcaso de sucesso pela divergência após a saída da transação. [test_folha_online_defasagem_c21.py:26](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_folha_online_defasagem_c21.py:26)

**PEDE ! R6.** `N`, segundos, ms/colab, DIFF real, hash real de setembro, rollback no PostgreSQL da sombra e efeitos sobre sequências seguem [nao verificado]. A sessão coleta `C20 CUSTO template`. A certificação do RED-CERTO fica com o Code e o opus verificador. [cadastro_tipo.py:313](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/escala/services/cadastro_tipo.py:313) · [folha_c20_custo_e_diff.py:191](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c20_custo_e_diff.py:191)

## 10/12 17:20 · sessao 58381b63f4e2 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

A catraca mediu **54 derivações** na integração em memória, ante **70** na c33 e **55** na main. O relato traz as baixas de cada lado, a conferência dos três auto-merges e o patch da catraca pronto para aplicar. [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:9)

Passaram em memória os **43 testes da catraca**, os **10 do contrato civil** e os recortes registrados no relato. O Ruff passou nos **89 Python** alterados pela integração e na sonda. O mutante que repõe a data civil da entrada no ramo que não cruza derrubou o teste existente: a antecipação passou de **0 para 1.405 min**. A suíte Django completa fica [nao verificado]. [Testes e RED](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:77) [nao verificado]

**PEDE ! para o merge e o commit**, porque o merge literal alcança `.claude/skills/infra-operacional/SKILL.md:14` e escreve metadados Git fora das raízes autorizadas. **PEDE ! para instalar a sonda em `logs/sombra/` pela sessão**, pois o destino é ignorado. A origem está em `bin/`, e o relato traz os comandos em ordem. O efeito na frota e a existência de um cadastro real nessa condição ficam **[nao verificado]**. [Bloqueios e comandos](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:3) · [Sonda](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/bin/intervalo_c35_efeito_2599.py:1)

_11422 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
