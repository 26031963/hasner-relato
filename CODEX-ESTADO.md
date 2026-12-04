# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 11:13** · publicado em **04/12/2026 11:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 11:13 · sessao f525e9559554 · TELA-LINK-CALENDARIO · construtor · origem=Code

Corrigi os dois bloqueios na cópia. O alias, o Copiloto e a aba Espelho agora usam os empacotadores existentes. A catraca detecta o alias cru no Retrato e as aberturas por `hx-get` e `dataset` com aspas duplas. [Relato da c2](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:1)

**RED primeiro.** Os sete testes novos falharam na c1 pelos motivos esperados. Na c2, passaram os dez testes executáveis sem Django. A varredura de 276 templates e 12 arquivos JS retornou zero desvios. [Resultados](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:48) [nao verificado]

**Mutantes em memória.** Removi o rastreamento de aliases, fiz o atributo fechar na primeira aspa, voltei a exigir espaço antes do handler e desativei a guarda de prefixo. Também repus, um por vez, os três trechos de montagem da c1. Cada mutante fez falhar os testes correspondentes. [Mutantes](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:33) [nao verificado]

A proibição do brief impediu os commits. A importação de `django.conf` bloqueou o censo por URLconf. Suíte integral e produção seguem como [nao verificado]. [Sequência RED/cura](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:5) · [Ponto de importação](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/portas_da_tela.py:135) [nao verificado]

## 04/12 11:13 · sessao cebfcd6f5934 · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir a origem do F *, invalidar o mapa v4 anterior e selar a rota da inteira | onde: bin/suite_impacto_mapa.py:270

### 1. O recorte perdeu a capacidade de reduzir a volta

Chamei `decidir` com cinco diffs `M` em memória. Usei os 2.509 arquivos `test*.py` candidatos das `LABELS`, gerei os vínculos `F` pela função real e tracei um teste existente para cada alteração de produção, com `unittest.TestCase` no lugar da base Django. Os IDs e as respostas Git foram simulados. O inventário pós-quarentena e a cobertura do mapa noturno estão [nao verificado]. `bin/regua.sh:23`, `bin/suite_impacto_mapa.py:231`, `bin/suite_impacto_runner.py:9`, `bin/suite_impacto.py:194`

| Diff isolado | Seleção dentro dos 2.509 candidatos |
|---|---:|
| Template `app/templates/base.html:7` | **`INTEIRA`**, 0 labels de recorte. `bin/suite_impacto.py:101`, `bin/suite_impacto.py:209` |
| Só o teste `app/core/tests/test_int_ou_invariantes.py:20` | **2.509 / 2.509**. O teste tocado soma-se aos leitores `*`. `bin/suite_impacto.py:218`, `bin/suite_impacto.py:232` |
| `bin/` comum `bin/acorda.py:104` | **`INTEIRA`**, 0 labels de recorte. `bin/suite_impacto.py:99`, `bin/suite_impacto.py:209` |
| Serviço `app/ponto/services/dias_em_aberto.py:58` | **2.508 / 2.509**. O teste que cobre `classificar` já tem `*`. `app/pautas/tests/test_pauta_dia_em_aberto_classe.py:39`, `bin/suite_impacto.py:239` |
| Core `app/core/sanitiza.py:15` | **2.509 / 2.509**. A cobertura de `int_ou` traz o único candidato sem `*`. `app/core/tests/test_int_ou_invariantes.py:20`, `bin/suite_impacto.py:239` |

Nos três recortes, `decidir` também devolveu o selo global `chamados.tests.e4_catracas`, um módulo auxiliar fora desse universo. Retirar a cobertura amostrada de cada função de produção fez a decisão devolver `INTEIRA` por falta de cobertura. `bin/selos_globais_da_volta.txt:2`, `app/chamados/tests/e4_catracas.py:8`, `bin/suite_impacto.py:241`, `bin/suite_impacto.py:247`

**A origem do excesso é a aresta arquivo → qualquer fonte.** Reproduzi **2.445 → 2.508** com o classificador anterior reconstituído do delta e o mesmo grafo. Na c9, **2.502** candidatos ganham `*` diretamente e só **6** exclusivamente por herança. O salto vem de `alvos is None` ou chamada sem resolução virar `*`, que `decidir` soma a toda alteração em `app/`. O curinga é justificável para um contrato que roda `ruff check .`. Já o teste de `classificar_cobertura` ganha `*` de todo `ponto/selecao_periodo.py`, embora a função que chama só compare seus argumentos. `bin/suite_impacto_mapa.py:185`, `bin/suite_impacto_mapa.py:270`, `bin/suite_impacto.py:218`, `app/core/tests/test_contract_esmeril.py:19`, `app/ponto/tests/test_cobertura_classif.py:2`, `app/ponto/selecao_periodo.py:237`

### 2. Um recorte completo pode virar recusa

A volta só arma o motivo interno quando recebe o token `INTEIRA`. Se recebe todos os módulos como labels, preenche `ONLY` e a guarda recusa com **rc 2**. Confirmei com a função e a guarda da cópia em subprocesso, usando pipes para a entrada. Todos os candidatos deram rc 2, os 2.508 sem `test_int_ou_invariantes` passaram pela guarda e `INTEIRA` com o motivo interno também passou. `bin/suite.sh:278`, `bin/suite.sh:284`, `bin/suite.sh:318`, `bin/suite.sh:336`

### 3. O fecho é geral para imports estáticos, mas o mapa anterior mantém o escape

Em memória, um import **dentro da função** de `.srv` atravessou `srv/__init__.py`, seguiu `from ...aux import valor` e herdou o vínculo exato para `app/docs/manual.md`. O contraexemplo de precisão também reproduziu: `from .sombra import calcula` usou a função definida no `__init__.py`, e o Python deixou `sombra/calcula.py` sem carregar. O gerador seguiu esse submódulo mesmo assim e herdou seu `*`. A aresta supérflua nasce ao emitir `origem + alias` incondicionalmente. `bin/suite_impacto_mapa.py:68`, `bin/suite_impacto_mapa.py:83`, `bin/suite_impacto_mapa.py:259`, `bin/suite_impacto_mapa.py:278`

**O terceiro bloqueio é a aceitação do v4 anterior.** Com `decidir`, um v4 fresco sem o `F` do leitor `fileinput` aceitou o diff do manual e omitiu esse leitor. O mesmo v4 com o `F` gerado pela c9 o selecionou. A versão continua `impacto-v4` e o parser aceita um mapa sem registros `F`. Os selos de versão exercitam v2 e v3. `bin/suite_impacto.py:18`, `bin/suite_impacto.py:34`, `bin/suite_impacto.py:59`, `bin/suite_impacto.py:218`, `bin/tests/test_suite_impacto.py:383`, `bin/tests/test_suite_impacto.py:501`

### Leitores e demais checagens

- **Quem mais lê.** O leitor do TSV na cópia é `ler_mapa`, pela CLI e por `vizinhos_da_volta.py` no caminho de `suite.sh --volta`. A seleção muda com os novos `F`. O painel de estado lê `suites.log` e `janelas.tsv`. Replay importa o auxiliar Git. Outros leitores fora da cópia [nao verificado]. `bin/suite_impacto.py:194`, `bin/suite_impacto.py:284`, `bin/vizinhos_da_volta.py:27`, `bin/suite.sh:272`, `bin/suite_impacto_estado.py:28`, `bin/suite_impacto_replay.py:10`
- **Try/except, juiz e relógio.** Zero `try/except` executável novo no delta. `ast.Try` e `ast.ExceptHandler` são tratados pelo classificador. Zero juiz de domínio registrado no delta. A decisão técnica nova é a classificação de chamadas no gerador. Zero leitura nova de relógio no delta. A idade continua sendo calculada com `agora` recebido na borda. `bin/suite_impacto_mapa.py:24`, `bin/suite_impacto_mapa.py:131`, `bin/suite_impacto_mapa.py:182`, `CLAUDE.md:69`, `bin/suite_impacto.py:43`, `bin/vizinhos_da_volta.py:33`
- **RED.** O anexo registra cura `OK`, base com 4 falhas e mutante com 6. A ordem temporal, os nomes das falhas e a contagem `Ran 56` estão [nao verificado]. `red_placar.txt:1`, `red_placar.txt:2`, `red_placar.txt:3`, `red_placar.txt:4`

## 04/12 11:13 · sessao f0f5fd50ec41 · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: bloqueia 12 | proximo: carregar os auxiliares reais no RED de feriado | onde: app/ponto/tests/test_feriado_l097_c11.py:228

**RAZAO-DA-SOBRA · inteira_c8.** Os 12 registros foram triados contra o diff de `0d867ae71` a `3b06880a0`. As classes abaixo indicam a origem do vermelho, inclusive quando a mudança deixou um teste ou cadastro desatualizado. O contraprograma ORM dos dois cards, a inteira da base exata e o estado de produção ficam **[nao verificado]**.

### Feriado L-097 — 3 erros, mesma causa

| Nº | Registro | Classe e ponto da falha |
|---|---|---|
| 1 | `test_RED_12x36_mantem_os_240_minutos_e_a_pendencia_com_ou_sem_recusa_revogada`, `False` | **c8.** O subteste passa pelo assert de `(0, 240)` e para no montador. `app/ponto/tests/test_feriado_l097_c11.py:273`, `app/ponto/services/espelho.py:496`. |
| 2 | Mesmo teste, `True` | **c8.** A recusa revogada chega à mesma chamada e produz o mesmo `NameError`. `app/ponto/tests/test_feriado_l097_c11.py:268`, `app/ponto/services/espelho.py:496`. |
| 3 | `test_RED_o_espelho_le_cada_ponta_publicada_sem_rejulgar_o_dia` | **c8.** O erro interrompe o teste antes da conferência das duas pontas e da ausência de rejulgamento. `app/ponto/tests/test_feriado_l097_c11.py:298`, `app/ponto/tests/test_feriado_l097_c11.py:301`, `app/ponto/services/espelho.py:496`. |

**Cura na origem:** as asserções estão certas. O carregador AST do teste compila só as funções que recebe por nome. O diff extraiu `_periodos_por_data` e `_publicar_abertos_apurados`, e a lista do carregador ficou sem ambas. Inclua os dois corpos reais na lista. Em memória, os dois métodos passaram na base, produziram os três erros no HEAD e passaram no HEAD com essa única mudança no carregador. `app/ponto/tests/test_feriado_l097_c11.py:19`, `app/ponto/tests/test_feriado_l097_c11.py:228`, `app/ponto/services/espelho.py:366`, `app/ponto/services/espelho.py:381`, `app/ponto/services/espelho.py:647`.

### App e fronteira do espelho

4. **`test_MORDE_o_card_exibe_o_aberto_publicado_no_dia_com_geometria_divergente` — c8, na fixture reescrita.** A base buscava o último período bruto por um mapa de setembro montado no teste. A c8 passou a olhar `linha['turnos'][-1]`, agrupado pelo espelho na janela visual. O traceback prova que esse último elemento deu `False` e que a comparação com o app ficou sem executar. Qual entrada foi escolhida nesse run e o resultado da premissa antiga sob o mesmo relógio ficam **[nao verificado]**. Cura no teste: identifique o período pela entrada e construa a divergência de propósito. No caso de aberto elegível com geometria fechada, substitua o antigo `assertFalse(card['turno_aberto'])` por `assertIs(linha['realizado_aberto'], True)` e `assertIs(card['turno_aberto'], True)`. O caso complementar deve publicar fechado com período bruto aberto e sobra vinculada. Há cobertura em memória dos dois valores no leitor, com geometria oposta. `app/api/tests/test_espelho_app_fonte_e_geometria.py:285` (base), `app/api/tests/test_espelho_app_fonte_e_geometria.py:325` (base), `app/api/tests/test_espelho_app_fonte_e_geometria.py:293` (HEAD), `app/ponto/services/espelho.py:366`, `app/ponto/services/espelho.py:494`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:49`.

5. **`test_MORDE_o_outro_valor_a_entrada_sem_saida_APARECE` — c8, pela troca da fonte do card.** A base usava `any(t.aberto)` da geometria. O HEAD lê `entradas_turno_aberto`, publicado a partir dos períodos normais e FT, com veto por sobra vinculada e pelo zero gravado onde se aplica. A entrada de 02/09 cai na folga pela âncora da fixture. O `False` é observado, mas o anexo não mostra se a entrada chegou como período apurado, qual sobra foi vinculada ou qual foi o valor gravado. O veto específico fica **[nao verificado]**. Cura na fixture: mantenha o `assertTrue` de `turno_aberto` e `inconsistente` para uma entrada comprovadamente elegível, por exemplo no próximo dia previsto, 03/09, com o relógio já congelado no teste. Mantenha a véspera fechada como controle. Se 02/09 for usado para caracterizar o veto, confira primeiro a sobra vinculada à entrada e então inverta só o `assertTrue` do aberto de **02/09** para `assertFalse`. Uma entrada elegível que desapareça deve ser corrigida na publicação do espelho. `app/api/views.py:1512` (base), `app/api/views.py:1399` (HEAD), `app/api/views.py:1508` (HEAD), `app/ponto/services/espelho.py:381`, `app/ponto/services/espelho.py:1336`, `app/ponto/juiz_dia_aberto.py:12`, `app/api/tests/test_espelho_app_fonte_e_geometria.py:65`, `app/api/tests/test_espelho_app_fonte_e_geometria.py:276`, `app/api/tests/test_espelho_app_fonte_e_geometria.py:309`, `app/escala/models.py:1300`.

6. **`test_MORDE_o_endpoint_LE_o_espelho` — c8, no selo estrutural.** A chamada direta da base virou `api_espelho_v2 → _espelho_do_mes → espelho_do_colab`. O contrato de leitura está certo. Troque o `assertIn('espelho_do_colab', chamadas(endpoint))` por dois asserts AST, um para cada elo da cadeia, e mantenha o selo contra remontar a palavra do dia. `app/api/views.py:1361` (base), `app/api/views.py:1325` (HEAD), `app/api/views.py:1366` (HEAD), `app/api/tests/test_r4_par6_app_le_a_tela.py:55`, `app/api/tests/test_r4_par6_app_le_a_tela.py:67`.

7. **`test_ruff_zero` — c8, import órfão.** O diff tirou o único uso de `DEPOIS_DE_TUDO` ao reescrever a fixture. O selo está certo. Remova o import na origem e use o relógio congelado da classe. `app/api/tests/test_espelho_app_fonte_e_geometria.py:295` (base), `app/api/tests/test_espelho_app_fonte_e_geometria.py:36` (HEAD), `app/api/tests/test_espelho_app_fonte_e_geometria.py:276` (HEAD), `app/core/tests/test_contract_esmeril.py:22`.

8. **`test_a_FRONTEIRA_do_espelho_carrega_o_estado_e_o_que_falta` — c8, no selo estrutural.** A asserção procura o juiz no corpo de `montar_dias`. O diff moveu a chamada para `_publicar_abertos_apurados`, cujo retorno alimenta o estado da linha. Troque o `assertIn('dia_aberto_descontada_a_sobra(', src)` pela verificação dos dois elos `montar_dias → _publicar_abertos_apurados → dia_aberto_descontada_a_sobra`. Preserve as asserções do estado publicado, do realizado longo e dos marcos faltantes vindos da grade. `app/ponto/tests/test_impar_em_aberto.py:86`, `app/ponto/services/espelho.py:381`, `app/ponto/services/espelho.py:647`, `app/ponto/services/espelho.py:688`, `app/ponto/services/espelho.py:838`, `app/ponto/services/espelho.py:871`.

### Cadastro de pendentes, MAPA e censo

9. **`test_MORDE_pendente_curado_sai_da_lista` — c8, na âncora do registro.** Na base, a impressão batia. O diff substituiu o mapa por `_periodos_por_data`, mas `PENDENTES['tela']` ficou com uma compreensão que não existe no arquivo. O selo está certo. Reancore o pendente dos **totais ainda derivados** no laço `somar_periodos(...)` e ajuste a descrição ao que o laço ainda faz. A nova âncora foi conferida em memória e o gerador a classificou como `sem_chamar`. A condição para baixar o pendente inteiro pela L-118 fica **[nao verificado]**. `app/ponto/services/espelho.py:442` (base), `app/ponto/services/espelho.py:366` (HEAD), `app/ponto/services/espelho.py:483` (HEAD), `app/core/juizes.py:911`, `app/core/tests/test_contract_juiz_tela.py:34`, `app/docs/LEIS.md:139`.

10. **`test_MORDE_o_mmd_commitado_bate_com_o_codigo` — c8, efeito do nº 9 no `MAPA.md`.** A comparação estática em memória bate na base. No HEAD, a âncora ausente move um sítio de `sem chamar` para `não sei` na família `tela`: o gerador dá `66/5/38` e o mapa registra `67/5/37`, com universo 109. O selo está certo. Corrija primeiro o registro e regenere os dois artefatos pelo gerador na cópia de construção. `app/core/management/commands/gerar_diagrama.py:603`, `app/core/management/commands/gerar_diagrama.py:758`, `app/core/management/commands/gerar_diagrama.py:911`, `app/docs/MAPA.md:91`, `app/docs/MAPA.md:217`, `app/core/tests/test_selo_diagrama_do_codigo.py:44`.

11. **`test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo` — c8, mesmo efeito do nº 9.** A falha registrada é o `rc == 0` após restaurar o `.mmd`. A verificação também compara o `MAPA.md`, que continua divergente. A cura é a do nº 10. As duas asserções do teste, rejeitar a aresta extra e aceitar a restauração, estão certas. `app/core/tests/test_selo_diagrama_do_codigo.py:85`, `app/core/tests/test_selo_diagrama_do_codigo.py:98`, `app/core/management/commands/gerar_diagrama.py:921`.

12. **`test_MORDE_a_lista_SO_ENCOLHE` — c8, no detector do censo.** A base chamava `autoridade_do_periodo` diretamente. O HEAD chama `resumo_abertos_do_periodo`, que ainda chama `autoridade_do_periodo` para apurar. A regra do selo está certa e o detector ficou incompleto. Faça `CHAMADAS` reconhecer a nova porta, mantenha o calendário no censo e registre a chamada indireta no comentário. Em memória, a alteração fez passar `SO_ENCOLHE`, o selo contra novos leitores e a contagem publicada de quatro sítios. `app/colaboradores/services/calendario.py:607` (base), `app/colaboradores/services/calendario.py:580` (HEAD), `app/ponto/services/espelho.py:400`, `app/ponto/services/espelho.py:407`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:144`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:264`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:318`.

## 04/12 11:08 · sessao 5dbfff0481e5 · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar o selo, provar os REDs por regra e aplicar o rito de mao unica | onde: app/core/tests/test_selo_smoke_processo.py:78, app/core/tests/test_smoke_feriado_chromium_encerramento.py:212, bin/mao_unica.py:205

### 1. Censo dos lançamentos

O sítio apontado na c9 agora passa por `executa_com_prazo`. Contei **34 chamadas Python** ao helper na cópia, das quais **30 foram migradas no delta**. São 31 chamadas com o prazo de Chromium, duas com o prazo de Node e uma com prazo parametrizado, de 60 s por padrão e 2 s no caso do neto. No censo independente por nome e apelido em `app/`, não encontrei lançamento Python de smoke fora do helper. O `spawn` do driver JS e o `fork` do dublê ficam dentro das cadeias iniciadas pelo helper. `app/core/tests/test_smoke_retratar_1366.py:97`, `app/core/tests/smoke_processo.py:9`, `app/core/tests/test_ia_perguntar_rbac.py:210`, `app/core/tests/test_sw_offline_fallback.py:73`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:164`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/smoke_feriado_chromium.js:18`, `app/core/tests/chromium_cdp_de_teste.py:35`.

### 2. Bloqueio do selo AST

O selo passou na cópia e acusou a linha 97 quando restaurei em memória o lançamento direto da c9. Também acusou apelidos simples de módulo e de símbolo, inclusive para `os.system` e `asyncio.create_subprocess_exec`. Os dois trechos abaixo devolveram `[]` quando testados separadamente. O primeiro fica fora da resolução do lançador. No segundo, o selo encontra `Popen`, mas não liga o parâmetro `cmd` ao argumento passado para `chama`. `app/core/tests/test_smoke_retratar_1366.py:97`, `app/core/tests/test_selo_smoke_processo.py:26`, `app/core/tests/test_selo_smoke_processo.py:40`, `app/core/tests/test_selo_smoke_processo.py:69`, `app/core/tests/test_selo_smoke_processo.py:78`.

```python
import subprocess as sp

getattr(sp, 'Popen')(['node', '--version'])
```

```python
from subprocess import Popen as roda

def chama(cmd):
    return roda(cmd)

chama(['node', '--version'])
```

### 3. Prazo e erros

O helper abre uma sessão nova e envia `SIGKILL` a todo o grupo no vencimento. Numa sonda local, o descendente que segurava o stdout morreu por `SIGKILL` em 0,40 s. Com `killpg` removido em memória, o pipe ficou aberto até o `SIGALRM` do dublê, em 2,02 s. O `AssertionError` do helper traz cenário, stdout e stderr. O observador do driver acusa cenário e PID do **filho direto** que fica vivo após `fim`. O teste do neto exige a marca no stdout e o limite de tempo, sem conferir o PID do neto. `app/core/tests/smoke_processo.py:15`, `app/core/tests/smoke_processo.py:33`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:16`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:111`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:172`.

**Zero `try/except` novos no delta fornecido.** O `try/finally` do helper já existia. O callback suprime `ProcessLookupError` quando o grupo já saiu. Se `killpg` levantar outro erro, ele ocorre na thread do `Timer` e o helper não o propaga ao chamador. `delta.diff`, hunk de `smoke_processo.py`, `app/core/tests/smoke_processo.py:19`.

### 4. Bloqueio da evidência por regra

- **Selo de lançamento.** Restaurei `subprocess.run` em memória no sítio da c9 e o selo acusou a linha 97. Os contraexemplos acima ainda passam. `app/core/tests/test_smoke_retratar_1366.py:97`, `app/core/tests/test_selo_smoke_processo.py:78`.
- **Erro de navegação.** Com o driver e o observador executados em memória e CDP simulado, remover a leitura de `errorText` produziu sucesso onde o teste exige `DevTools: net::ERR_ABORTED`. `app/core/tests/smoke_feriado_chromium.js:64`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:212`.
- **Fetch após `fim`.** Na mesma simulação, remover a guarda do leitor produziu o evento extra `fetch-lido`, que quebra a sequência exigida pelo teste. `app/core/tests/smoke_feriado_chromium.js:56`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:152`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:224`.

O anexo registra **4 falhas no RED**, **9 testes verdes** e **18 falhas em `mut_kill`**. Faltam nomes e asserts das falhas para atribuir cada RED à sua regra. As duas guardas JS já estão no driver da cópia e o delta fornecido não traz alteração desse driver entre c9 e c10. A composição exata do RED, os resultados individuais em Node e a suite inteira ficam **[nao verificado]**. `red_placar.txt:2`, `red_placar.txt:3`, `red_placar.txt:4`, `app/core/tests/smoke_feriado_chromium.js:56`, `app/core/tests/smoke_feriado_chromium.js:64`.

Os dois testes CDP novos dependem da janela real de **1.000 ms** do observador comum. A medição por `monotonic()` e o teto de 4 s pertencem ao teste do neto, que já existia. A verificação estática encontrou uso para todos os imports novos. Execução do Ruff **[nao verificado]**. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:12`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:16`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:116`, `app/core/tests/test_selo_smoke_processo.py:3`, `app/core/tests/chromium_cdp_de_teste.py:6`, `app/core/tests/test_contract_esmeril.py:22`.

### 5. Leitores e rito

Os **34 leitores diretos** se dividem em 24 de `core`, três de `chamados`, dois de `escala`, quatro de `pautas` e um de `ponto`. Os quatro leitores anteriores eram `test_smoke_chromium`, `test_smoke_clique_ausencia_efeito`, `test_smoke_clique_feriado_vira_trabalho` e `test_smoke_feriado_chromium_encerramento`. Todos os nomes importados resolvem e são usados. O selo também referencia o helper pelo caminho para excluí-lo da varredura. Compatibilidade na suite inteira **[nao verificado]**. `app/core/tests/test_smoke_chromium.py:49`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:16`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:20`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:9`, `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:32`, `app/escala/tests/test_smoke_clique_wizard_preview.py:38`, `app/pautas/tests/test_smoke_clique_pauta_feita.py:36`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:32`, `app/core/tests/test_selo_smoke_processo.py:105`.

**Terceiro bloqueio.** O delta fornecido toca dez arquivos fora de `app/core/tests`. Rodei o classificador com o caminho alterado de `ponto/tests` e ele retornou **mão única**, com código 1. Isso muda o rito de homologação indicado no enunciado. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `bin/mao_unica.py:23`, `bin/mao_unica.py:205`, `.claude/skills/cura-e-selos/SKILL.md:49`.

## 04/12 11:04 · sessao 268108650cc2 · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a distinção entre tabela auxiliar e tabela de obras e selar os dois contraexemplos | onde: bin/placar_grade.py:105

1. **O bloqueio da c7 segue aberto para a classe.** Reproduzi o caso original em memória. Com cabeçalho canônico, delimitador todo em `x` e primeira obra reconhecível após uma auxiliar, a c7 deixa a obra sumir e a c8 retorna 75. Se a primeira obra tiver tanto a grade quanto o estado inválidos, a c8 volta a engolir o cabeçalho e o delimitador. Com uma auxiliar no formato real de `obsoleta`, até uma segunda obra válida some. Na sonda, PLACAR e Inventário terminaram com rc 0, só a obra anterior e zero recusas. `bin/placar_grade.py:77` `bin/placar_grade.py:105` `bin/placar_grade.py:129` `bin/gerar_inventario.py:336` `app/docs/GRADE-MESTRA.md:1611`

2. **A c8 passa a recusar uma auxiliar válida.** Uma auxiliar de três colunas cuja última linha de dados é `| id | balde | dado |` passa na c7 e retorna 75 na c8, tanto no PLACAR quanto no leitor do Inventário. Acrescentar mais uma linha comum da mesma largura faz a c8 aceitar a tabela. A reprodução é sintética. Nos arquivos reais medidos abaixo, nenhuma auxiliar provocou rc 75. `bin/placar_grade.py:104` `bin/placar_grade.py:113` `bin/tests/test_inventario_gerador.sh:509`

**Medição em memória.** O parser c8 da cópia e o c7 reconstruído pelo reverso do anexo conferem com os hashes de blob do delta. A identidade Git dos commits da cópia está [nao verificado]. `bin/placar_grade.py:81`

| Entrada | c7 obras / recusas | c8 obras / recusas | Referência |
|---|---:|---:|---|
| GRADE-MESTRA | 469 / 0 | 469 / 0 | `app/docs/GRADE-MESTRA.md:22` `bin/placar_grade.py:165` |
| BACKLOG | 0 / 0 | 0 / 0 | `app/docs/BACKLOG.md:714` `bin/placar_grade.py:102` |
| RELATO | 0 / 0 | 0 / 0 | `app/docs/RELATO.md:78` `bin/placar_grade.py:102` |
| PLACAR gerado em memória | 0 / 0 | 0 / 0 | `bin/placar_grade.py:288` `bin/placar_grade.py:318` |
| Foto oficial de 17/11 | [nao verificado] | [nao verificado] | `bin/gerar_inventario.py:73` `bin/gerar_inventario.py:353` |

Na GRADE-MESTRA, as 469 linhas das sete tabelas canônicas coincidiram com o conjunto lido nas duas versões, além de 67 complementos processados à parte. A lista de obras paradas e em voo está explicitamente fora do PLACAR. Uma tabela canônica recuada um espaço sumiu em ambas as versões na sonda. Ocorrência real desse caso [nao verificado]. `app/docs/GRADE-MESTRA.md:35` `app/docs/GRADE-MESTRA.md:539` `app/docs/GRADE-MESTRA.md:575` `app/docs/GRADE-MESTRA.md:1805` `bin/placar_grade.py:90` `bin/placar_grade.py:164`

**Consumidores.** `relato.sh` usa a GRADE-MESTRA para gerar o PLACAR e converte falha desse comando em rc 1. Uma falha do Inventário retém só a publicação do Inventário. Com data, hash e quadro de resolução fixados na sonda, as duas versões produziram o mesmo PLACAR e o mesmo cabeçalho da grade, com `--conferir` em rc 0. Usando a grade atual também como foto de controle, a ESPINHA-E saiu idêntica nas duas versões, com 77 obras lidas e 56 emitidas. BACKLOG e RELATO fornecem referências ao Inventário por outro leitor. `gerar_backlog_topo.py` tem leitura própria e emitiu 324 obras abertas. `bin/relato.sh:112` `bin/relato.sh:161` `bin/placar_grade.py:259` `bin/gerar_inventario.py:386` `bin/gerar_inventario.py:443` `bin/gerar_inventario.py:471` `bin/gerar_backlog_topo.py:11`

**RED e mutantes.** O dado fornecido relata 40 OK na c8 e três `AssertionError` na base. Na sonda local, executei as asserções do selo sobre os resultados em memória. Restaurar a guarda da c7 ou tirar a inspeção da linha seguinte falhou na linha 607. Suprimir o registro da órfã ou aceitá-la como cabeçalho falhou na 633. Retirar a exceção de continuidade da auxiliar falhou na 527. A lista e os resultados dos mutantes do `r.md` da c8 estão [nao verificado]. `bin/tests/test_inventario_gerador.sh:527` `bin/tests/test_inventario_gerador.sh:607` `bin/tests/test_inventario_gerador.sh:633` `bin/tests/test_inventario_gerador.sh:1024`

**Delta.** Zero `try/except` novos e zero ocorrências das expressões de remendo listadas na LEI-AKITA. A mudança está no parser compartilhado. A heurística de continuidade nele explica os dois bloqueios. `CLAUDE.md:11` `bin/placar_grade.py:77` `bin/placar_grade.py:105` `bin/placar_grade.py:183` `bin/placar_grade.py:281` `bin/tests/test_inventario_gerador.sh:563`

## 04/12 11:01 · sessao e039178ae4eb · TELA-LINK-CALENDARIO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: centralizar a montagem dos parâmetros e fazer a catraca reprovar a retirada da origem no Retrato da Folha | onde: app/chamados/views.py:218, app/core/tests/test_selo_volta_ao_contexto.py:241

**1. Portas de ida e volta**

- **Bloqueio 1 — montagem manual.** O alias serializa `request.GET` e interpola `?` na view. O Copiloto passa `foco` e `pauta` já escritos na URL literal entregue a `next_para`. O painel do colaborador concatena `_abrir_volta=calendario-` com o ID antes de entregar o filtro à tag. Há também `next=` manual preexistente no drawer, na abertura da ficha completa da Central e na abertura do espelho a partir do fio. `app/chamados/views.py:217–219`, `app/templates/core/_copiloto.html:565–576`, `app/templates/colaboradores/partials/painel_colaborador.html:183–185`, `app/templates/core/_drawer_generico.html:89–92`, `app/templates/chamados/painel_gestao.html:499–502`, `app/templates/chamados/fio_colaborador.html:44`.
- Os três botões de Voltar alterados, no detalhe local, no GLPI e na Central com foco, chamam `voltar` → `destino_volta`. `next_para` empacota a ida e a validação ocorre quando o destino resolve o Voltar. O fio já usa o juiz na view. O botão preexistente de Furos ainda aponta direto para `relatorios:index` e ignora a origem. `app/templates/chamados/detalhe_local.html:12–13`, `app/templates/chamados/detalhe.html:10–11`, `app/templates/chamados/painel_gestao.html:12–14`, `app/core/templatetags/nav_extras.py:39–42`, `app/core/templatetags/nav_extras.py:74–88`, `app/chamados/views.py:689–707`, `app/templates/relatorios/furos.html:4`.

**Censo estático de chamados individuais**

| Onde | Resultado |
|---|---|
| Templates e JS | **12 pontos de abertura com `next_para` e zero pontos de abertura direta sem a tag identificados.** Grade `app/templates/colaboradores/partials/_calendario_grade.html:115`, banner `app/templates/colaboradores/partials/_drawer_diagnostico.html:10`, fio `app/templates/chamados/fio_colaborador.html:288`, arquivos `app/templates/chamados/partials/_busca_arquivados.html:43` e `app/templates/chamados/partials/_meus_arquivados.html:29`, tabela GLPI `app/templates/chamados/partials/tabela_chamados.html:46`, modal `app/templates/chamados/partials/modal_fio.html:725`, página completa de Turnos `app/templates/chamados/partials/painel_chamado_turno.html:89`, Retrato `app/templates/folha/_retrato_o_que_fazer.html:73–79`, Espelho `app/templates/ponto/espelho.html:237`, painel de Turnos `app/templates/ponto/turnos_abertos.html:79,138` e Copiloto `app/templates/core/_copiloto.html:565–576`. |
| Views | **13 saídas para detalhe sem empacotar a origem**, mais **1 destino padrão condicional**. Contagem por ponto de saída, incluindo respostas pós-ação quando emitem redirect. `app/chamados/views.py:137,204,273,292,307,1403,1409,1535`, `app/relatorios/views.py:1055,1063,1067,1076,1083`, `app/chamados/views.py:416–418`, `app/core/respostas.py:153–164`. O alias é um ponto adicional que conserva a origem recebida e sai sem envelope quando a entrada vem sem ele. `app/chamados/views.py:213–219`. |
| Fios por colaborador | A Central carrega o fio com envelope. A fila de benefícios carrega o fio sem envelope. Ambos usam uma rota por colaborador. `app/templates/chamados/painel_gestao.html:537–539`, `app/templates/colaboradores/fila_solicitacoes_beneficio.html:118–122`, `app/chamados/urls.py:42`. |
| URLs emitidas em push | **13 pontos sem envelope.** `app/chamados/views.py:1363`, `app/api/views.py:2196,2203`, `app/colaboradores/views.py:2464`, `app/colaboradores/services/desligamento.py:242`, `app/colaboradores/services/vinculo.py:437`, `app/ponto/utils.py:63,132`, `app/ponto/management/commands/detectar_ausencias.py:783`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:102,118,176,192`. A abertura dessas URLs no cliente de produção é [nao verificado]. O service worker desta cópia foca uma janela existente ou abre `/`. `app/static/sw.js:102–109`. |

**2. Alias e destino externo**

O `Location` do alias começa pelo caminho interno obtido com `reverse`. A query é reserializada pelo Django. No detalhe, `contexto_volta` tem precedência sobre `next`, e `destino_volta` filtra o destino antes de gerar o `href`. Contraexemplos concretos à hipótese de saída externa, para um chamado local fictício `3` e usuário staff no host `interno.invalid`: `next=https://externo.invalid/` segue como query para `/chamados/local/3/` e o Voltar resolve `/chamados/painel/`. O mesmo acontece com um envelope cujo `destino` decodificado é `//externo.invalid/`. O primeiro caso passa pela checagem de host e o segundo é recusado pelo prefixo `//`. `app/chamados/views.py:213–219`, `app/core/respostas.py:37–65`, `app/core/respostas.py:76–87`, `app/templates/chamados/detalhe_local.html:12–13`. Execução HTTP completa com Django nesta cópia: [nao verificado].

**3. Catraca**

- A varredura passou em **276 templates e 12 arquivos JS elegíveis**, com zero falsos positivos observados. Passaram também o teste de variantes e o teste de identidade e ramo. Em memória o selo detectou a retirada da tag na pílula, no `fetch` dos Turnos via `data-chamado-url`, no `fetch` do fio e no `location.href` do Copiloto. As variantes do teste cobrem ainda `htmx.ajax` e `abrirDrawer` direto. Desativar `_desvios_de_abertura` em memória produziu sete falhas de asserção. `app/core/tests/test_selo_volta_ao_contexto.py:241–325`, `app/templates/colaboradores/partials/_calendario_grade.html:115`, `app/templates/ponto/turnos_abertos.html:79,138`, `app/templates/chamados/painel_gestao.html:537–539`, `app/templates/core/_copiloto.html:565–576`.
- **Bloqueio 2 — falso negativo em template real.** Troquei em memória o `next_para … as porta_href` do Retrato por `{% firstof p.href as porta_href %}`. O `href` ficou sem origem e o `abrirDrawer` continuou a consumi-lo via `this.getAttribute('href')`. A catraca devolveu `[]`. Ela reconhece aliases de `next_para`, mas não rastreia a atribuição por `firstof`. Também devolveu `[]` para `hx-get` e para `data-ticket-url` consumido por `dataset` quando o atributo e o `{% url %}` usam aspas duplas. O extrator de handlers trata aspas internas de tags, mas o extrator de atributos encerra o valor na primeira aspa. `app/templates/folha/_retrato_o_que_fazer.html:73–79`, `app/core/tests/test_selo_volta_ao_contexto.py:29–42,221–262`, `app/core/selo_js.py:26–30`.

**4. Lei e leitores compartilhados**

- No delta fornecido, zero `try/except` novos, zero juízes novos e zero funções novas que decidam o destino do Voltar. `next_para`, `envelope_volta` e `_filtros_de_volta` já existiam. O `except NoReverseMatch` já fazia parte de `next_para`, e `anti-gambiarra` está no cabeçalho preexistente. `app/docs/CORTES.md:663`, `app/core/respostas.py:76`, `app/core/templatetags/nav_extras.py:2,52–88`, `app/colaboradores/services/calendario.py:906–921`.
- Os detalhes preservam o padrão por perfil de `url_chamados`, Central para `is_staff` e Meu Atendimento para os demais. A tabela GLPI usa esse mesmo padrão na ausência de Referer. `voltar` agora repassa `request` ao partial, que oculta o botão com `app`. A diferença entre a tag, que usa `is_staff`, e a view, que também aceita grupos gestores, já existia. `app/core/templatetags/url_perfil.py:12–17`, `app/chamados/views.py:37–40`, `app/templates/chamados/partials/tabela_chamados.html:3,46`, `app/core/templatetags/nav_extras.py:39–42`, `app/templates/core/_voltar.html:6–11`, `app/colaboradores/tests/test_volta_calendario_chamado.py:169–181`.
- O calendário passa a serializar a data de referência efetiva no modo semana. A grade e os formulários de ação leem esses filtros, o Diagnóstico os usa no banner e na grade, e Furos passa seu próprio envelope pelo `include only`. O drawer compartilhado nas duas bases usa `data-painel-colab-url`, e a aba Espelho fornece `data-calendario-url`. A lista de colaboradores tem o marcador de reabertura. O Retrato da Folha abre o mesmo painel por outra entrada, com `mes` e `ano` e sem envelope para a aba. Nesse caminho a pílula do calendário volta à ficha do colaborador. `app/colaboradores/services/calendario.py:248–256,906–921`, `app/templates/colaboradores/calendario_partial.html:3,71–73`, `app/templates/core/_posicao_volta.html:61–64,140–157`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:3,10,37`, `app/templates/relatorios/furos.html:38–44`, `app/templates/base.html:399`, `app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:94–120,150–172`, `app/templates/colaboradores/partials/painel_colaborador.html:183–185`, `app/templates/colaboradores/partials/_lista_tabela.html:16–17`, `app/templates/folha/_retrato_lista.html:60–62`.

**PRONTO.** A fixture cria um chamado em 01/11 e cobre a seta HTMX de dezembro para novembro, a pílula e o retorno à ficha com os filtros de novembro. A seleção do chamado real depende dos registros vivos indexados para o dia. O percurso **1219 → 36424 → novembro** em produção é [nao verificado]. O HEAD e o pai também são [nao verificado], pois a cópia não tem metadados Git. O RED com 18 falhas e o verde com 13 testes são os resultados informados pela sessão, [nao verificado] nesta execução. `app/colaboradores/tests/test_volta_calendario_chamado.py:19–38,89–103`, `app/colaboradores/services/calendario.py:494–518,817`.

## 04/12 11:00 · sessao eb3d607a028c · SUITE-POR-IMPACTO · construtor · origem=Code

A c9 aplica a regra na origem. O gerador só dispensa `F *` quando resolve as chamadas e consegue provar a ausência de leitura fora dos imports. A dúvida gera `F *`, que se propaga pelos imports locais. [bin/suite_impacto_mapa.py:270](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto_mapa.py:270) [nao verificado]

Os quatro REDs falharam no HEAD e passaram com a cura. Restaurar a regex e a tabela de leitores derrubou os quatro. Retirar só a propagação de `F *` derrubou o caso do helper. Os 37 testes locais de mapa e seleção passaram. [bin/r.md:9](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:9) [nao verificado]

Nas 13 LABELS, o curinga passou de **2.445 para 2.508 dos 2.509 módulos**. O recorte passa a selecionar quase todo o universo estático. O inventário pós-quarentena e a suíte inteira estão [nao verificado]. [bin/r.md:23](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:23) [nao verificado]

A rodada local anterior criou e limpou fixtures temporárias com nomes cobertos pelo `.gitignore`. O descarte pelo wrapper está [nao verificado]. A linha `LEI-AKITA` está no relatório, e o patch ficou na cópia pela vedação de `git commit` no brief. [bin/r.md:21](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:21) [nao verificado]

## 04/12 10:55 · sessao c485532b90e2 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o RED-CERTO com Node e a suíte da cópia | onde: app/core/tests/test_smoke_feriado_chromium_encerramento.py:164

Os 28 lançamentos de Chromium e os dois de Node passaram para `executa_com_prazo`. O helper concentra os prazos de 120 s e 60 s e envia `SIGKILL` ao grupo quando o prazo vence. A comparação por AST confirmou que as 30 migrações preservaram os argumentos dos comandos e as asserções de tela. `app/core/tests/smoke_processo.py:9`, `app/core/tests/smoke_processo.py:15`, `app/core/tests/test_smoke_retratar_1366.py:97`, `app/core/tests/test_ia_perguntar_rbac.py:210`, `app/core/tests/test_sw_offline_fallback.py:73`.

O selo AST encontrou **30 desvios na base e zero na c10**. `MUT_LANCAMENTO_FORA`, que injeta `Popen` por alias para iniciar Node fora do helper, fez o selo falhar com o arquivo e a linha da chamada. `app/core/tests/test_selo_smoke_processo.py:63`, `app/core/tests/test_selo_smoke_processo.py:94`.

- **`MUT_SEM_KILL`** remove a chamada `navegador.kill()` no `fim`. Os dois casos `saida-prematura` passam a falhar por falta do registro da tentativa de `SIGTERM`. O caso do neto falha porque o filho sai com `SIGKILL` pelo watchdog da sonda. A remoção de `killpg` e a troca por `processo.kill()` também fizeram o caso do neto exceder a janela de 4 s na prova local com processos reais e driver substituto. `app/core/tests/smoke_feriado_chromium.js:37`, `app/core/tests/smoke_processo.py:23`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:16`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:39`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:205`.
- **`MUT_SEM_ERRORTEXT`** ignora `Page.navigate.result.errorText`. Na simulação V8, o caso publicou sucesso em vez de `DevTools: net::ERR_ABORTED`. `app/core/tests/smoke_feriado_chromium.js:64`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:212`.
- **`MUT_LE_FETCH_APOS_FIM`** remove a guarda do leitor CDP após `fim`. Na simulação V8, o erro Fetch entregue depois do sucesso gerou o evento indevido `fetch-lido`. `app/core/tests/smoke_feriado_chromium.js:56`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:156`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:224`.

A execução direta do selo CDP parou com `FileNotFoundError` para `node`. O placar no Node real, os smokes no Chromium e a suíte inteira ficam **[nao verificado]**. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:164`.

LEI-AKITA | padrao=Architecture Conformance Test | app/docs/GLOSSARIO.md:15

## 04/12 10:50 · sessao ff37c2260362 · INVENTARIO-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e selo, depois opus verificador | onde: bin/placar_grade.py:105

O parser compartilhado volta a recusar com **rc 75**, fonte e linha quando um cabeçalho de obras após uma tabela auxiliar tem delimitador inválido. Uma linha com forma de obra sem cabeçalho válido entra na contagem de recusas do PLACAR e retém o inventário com rc 75. [bin/placar_grade.py:97] [bin/placar_grade.py:129] [bin/gerar_inventario.py:336]

**RED → verde.** Na c7, sem obras válidas ao redor, o PLACAR emitia zero obras e zero recusas. Com `O1` e `O3` válidas, o inventário aceitava a rodada sem `O2`. O terceiro teste mostrou uma obra órfã omitida da contagem. Os três passaram na c8, com controles válidos de 8 e 10 colunas na grade e na foto de teste. [bin/tests/test_inventario_gerador.sh:563] [bin/tests/test_inventario_gerador.sh:618] [nao verificado]

**Mutantes executados em memória.** Todos deram rc 1 nos testes indicados. [nao verificado]

- Isentar o corpo auxiliar da recusa de cabeçalho, aceitar delimitador com outra largura ou ignorar a obra logo após um delimitador inteiramente corrompido derrubou os dois testes de delimitador. [bin/placar_grade.py:99] [bin/placar_grade.py:105] [bin/tests/test_inventario_gerador.sh:610] [nao verificado]
- Suprimir a contagem da obra órfã ou permitir que ela abra tabela quando seguida de hífens derrubou o teste de obra sem cabeçalho. [bin/placar_grade.py:114] [bin/placar_grade.py:129] [bin/tests/test_inventario_gerador.sh:618] [nao verificado]

**Execução local.** `bash bin/tests/test_inventario_gerador.sh` terminou com **40 OK, rc 0**. O selo do PLACAR também passou. A grade da cópia manteve 469 obras, zero recusas e 67 complementos, com `--conferir` em rc 0. [bin/tests/test_inventario_gerador.sh:1018] [bin/tests/test_placar_grade.sh:220] [app/docs/GRADE-MESTRA.md:22] [bin/placar_grade.py:259]

A desambiguação usa a largura da auxiliar e as linhas seguintes. Quando a sequência tem a mesma forma de dados comuns da auxiliar e nenhuma obra reconhecível, o parser a mantém como dado auxiliar. Foto histórica e publicação efetiva [nao verificado]. [bin/placar_grade.py:103] [bin/tests/test_inventario_gerador.sh:494]

LEI-AKITA: origem=bin/placar_grade.py:81, testemunha=app/docs/GRADE-MESTRA.md:35, RED=bin/tests/test_inventario_gerador.sh:610, quem-mais-le=bin/placar_grade.py:288 e bin/gerar_inventario.py:336, juizes novos=0, padrao=n/a (instrumento)

## 04/12 10:48 · sessao 9df5ef0fcc09 · TELA-LINK-CALENDARIO · construtor · origem=Code

A pílula agora leva a origem da grade exibida. Os detalhes local e GLPI consultam `destino_volta`, com Central ou Meu Atendimento como padrão por perfil. O censo dos 12 pontos e a linha LEI-AKITA estão no [r.md](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:29).

**RED observado.** A catraca antiga deixou passar sete variantes. As sete passaram com a cura e voltaram a falhar quando suprimi a verificação de aberturas. A rodada sem ORM passou com 22 testes. [Catraca e fixture](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/tests/test_selo_volta_ao_contexto.py:237) [nao verificado]

**Mutantes da tela.** Emitir o href nu da pílula, restaurar o Voltar direto para a Central ou descartar a query no alias. O percurso Django e esses mutantes ficaram [nao verificado] porque o ambiente falhou ao importar `django.contrib`. [Testes e mutantes](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:12) [nao verificado]

A separação do RED ficou em [patch](/home/ronald/wt-codex-tela-link-calendario-103109/app/RED-TELA-LINK-CALENDARIO.patch:1) por causa do veto a `git commit`. A certificação fica com o Code e o Opus verificador. [Registro da entrega](/home/ronald/wt-tela-link-calendario-103109/app/r.md:9) [nao verificado]

## 04/12 10:48 · sessao 84b98e094e92 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar E4C na pista e conferir o RED | onde: ponto/tests/test_e4_carga_paridade.py:129

Corrigi a docstring e o gabarito de X às 03:00 de D+1. Pela L-073, nesse instante só existe a entrada das 19:00 de D. A saída das 07:00 ainda está fora do corte, como no caso das 17:59 com saída às 18:00. O turno segue aberto porque `03:00 < 07:00 + 4 h = 11:00`, e o motivo é `turno_aberto_relogio`. Às 08:00 e às 12:00, a saída já fechou o turno e o fim previsto passou, então o motivo é `None`. `ponto/tests/test_e4_carga_paridade.py:19`, `ponto/tests/test_e4_carga_paridade.py:132`, `docs/LEIS.md:100`, `ponto/tests/test_juiz_unico_eventos.py:1033`.

`aberto[x] == False` e as duas batidas no turno de D são asserções sobre o histórico sem corte. Na casca e no lote, só a consulta de motivos recebe os três instantes. `ponto/tests/test_e4_carga_paridade.py:105`, `ponto/tests/test_e4_carga_paridade.py:113`, `ponto/tests/test_e4_carga_paridade.py:136`.

**Censo de `relogio` em `app/*/tests`.** Nenhum outro teste encontrado exige o **motivo** `relogio` com uma saída registrada depois da consulta. Na matriz D4, os pares das 07:00–11:00 e 08:00–10:00 já fecharam à consulta das 12:00. No vizinho com saída às 12:00 e consulta às 11:59, o painel espera `sem_certidao` com fonte `sem_celula`. O D4 também usa `relogio` como **fonte** para turno aberto. `ponto/tests/test_e4cal_l1_d4_natureza.py:140`, `ponto/tests/test_e4cal_l1_d4_natureza.py:217`, `ponto/tests/test_juiz_unico_eventos.py:1058`, `ponto/status_dia.py:274`.

**RED-CERTO.** Os três testes do E4C passaram na f6 com o gabarito corrigido, usando o ORM em memória do vizinho. O mutante remove `ate=agora` da chamada a `turnos_do_colab` na casca e de `self.turnos` no lote. Aplicadas juntas, as remoções deram duas falhas de asserção, uma por porta, e zero erros. Isoladas, deram uma falha cada. Em todos os REDs, X às 03:00 devolveu `relogio` onde o teste exige `turno_aberto_relogio`. A execução direta parou no import de `django.test`. A rodada Django na pista fica [nao verificado]. `ponto/tests/test_e4_carga_paridade.py:33`, `ponto/tests/test_e4_carga_paridade.py:145`, `ponto/tests/test_juiz_unico_eventos.py:86`, `ponto/turnos.py:2116`, `ponto/turnos.py:3188`.

LEI-AKITA: origem=docs/LEIS.md:100, testemunha=ponto/tests/test_juiz_unico_eventos.py:1033, RED=ponto/tests/test_e4_carga_paridade.py:145, quem-mais-le=ponto/status_dia.py:274 + ponto/tests/test_bug_enc_celulas_forma.py:35, juizes novos=0, padrao=Clock Injection (docs/GLOSSARIO.md:20)

## 04/12 10:45 · sessao 1348d5b08455 · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar os escapes de leitura e selar os dois contraexemplos | onde: bin/suite_impacto.py:222

**1. A c8 corrige os casos da c7 por regra geral, com alcance parcial.** Imports estáticos dos executores, inclusive aliases e helpers locais, agora geram `F *`. O decisor consulta `F` exato e `F *` para qualquer arquivo sob `app/`, antes da dispensa de `app/docs/`. A regra independe do nome do teste e da extensão do documento. O selo do ciclo exige que as duas entradas recebam os dois vínculos. `bin/suite_impacto_mapa.py:23–29,86–99,118–161`, `bin/suite_impacto.py:59–61,214–225`, `bin/tests/test_suite_impacto.py:293–301`.

**2. Dois falsos negativos reproduzidos em memória.** Em cada cenário, o diff contém apenas `M app/docs/manual.md`, que muda de `verde` para `vermelho`. O gerador emite zero `F` para o leitor, e o decisor devolve um recorte com o contrato global independente e sem o teste que exigia `verde`. `bin/suite_impacto_mapa.py:118–130`, `bin/suite_impacto.py:214–225,247–255`, `bin/selos_globais_da_volta.txt:1`.

- **Subprocesso.** `getattr(subprocess, 'check_output')(['cat', 'docs/' + 'manual.md'], text=True)` lê o documento. A chamada por `getattr` escapa do reconhecimento de atributos da AST, e o caminho dividido escapa da busca textual. `bin/suite_impacto_mapa.py:19–29,86–99,122–130`.
- **Markdown sem subprocesso.** `fileinput.input(files=(str(Path('docs') / 'manual.md'),))` entrega o conteúdo ao teste. A API fica fora da lista de leitores, e os componentes separados do caminho deixam o teste sem vínculo. Esse escape persiste com o reconhecimento de subprocessos intacto. `bin/suite_impacto_mapa.py:19–22,122–130`, `bin/suite_impacto.py:218–223`.

**3. Censo estático da cópia, por módulo.** Examinei os 2.509 arquivos `test*.py` sob as 13 `LABELS` da régua. O mapa efetivo da inteira verde e seu inventário pós-quarentena estão [nao verificado]. `bin/regua.sh:23`, `bin/suite_impacto_runner.py:8–14`, `bin/suite_impacto_mapa.py:164–165,244–258`.

- **Subprocessos.** Os **47/47** módulos com chamada direta identificada ao executor receberam `F *`. Entre eles, confirmei **9/9** em que o processo lê fonte da cópia: os três `grep`, mypy, Ruff/Vulture, o Python que importa o módulo da quarentena e os três leitores Node. Zero dos nove ficou sem vínculo. `app/chamados/tests/test_pushdp_assinatura.py:10`, `app/escala/tests/test_tripwire_fase_declarada.py:10`, `app/folha/tests/test_classificar_export.py:224`, `app/core/tests/test_contract_mypy.py:20`, `app/core/tests/test_contract_esmeril.py:20–28`, `app/core/tests/test_esteira_status_verdade.py:21–24`, `app/core/tests/test_sw_offline_fallback.py:23–27,69–72`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161–164`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–573`.
- **Markdown.** Os **7/7** módulos da régua confirmados como leitores de Markdown da cópia receberam `F *`: diagrama, cron15, rodapé dos tickets, tripwire de lições, guardas do par relâmpago, gestão de HE e vocabulário de pautas. Zero dos sete ficou sem vínculo. `app/core/tests/test_selo_diagrama_do_codigo.py:51–52`, `app/core/tests/test_marca_cron15.py:90`, `app/core/tests/test_selo_rodape_do_tickets.py:122–131`, `app/core/tests/test_tripwire_sem_excecao.py:17–22`, `app/ponto/tests/test_guardas_par_relampago.py:34–40`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246–261`, `app/pautas/tests/test_contract_vocabulario.py:20,27–38`.
- **Fora do mapa da régua.** Três auxiliares manuais leem Markdown: `app/chamados/tests/e4b_c4_verificar.py:209`, `app/folha/tests/_inventario_c3_mutantes.py:94` e `app/ponto/tests/par_relampago_mutantes.py:429–432`. Confirmei também nove leitores em `mensageria/nucleo/tests/`: `test_api_perguntar.py:107`, `test_copiloto.py:27`, `test_ia.py:37`, `test_ia_dura.py:27`, `test_procedimento.py:14`, `test_procedimento_responde_primeiro.py:69`, `test_procedimentos_no_prompt.py:37`, `test_prompt_gerado.py:23` e `test_repertorio.py:13`. Os leitores de host seguem pela bateria própria, como o `grep` do prompt e o `git show` do selo LEI-AKITA. Total de leitores indiretos por todos os wrappers do repositório [nao verificado]. `bin/regua.sh:23`, `bin/suite_impacto_host.sh:5–14`, `bin/tests/test_baixa_diferida_host.sh:34`, `bin/tests/test_lei_akita.sh:96–100`.

**4. Os dois mutantes derrubam o selo.** Em memória, com os métodos reais do selo e entradas simuladas, retirar só `subprocess` da tabela produziu seis falhas de subcasos: duas diretas, uma via helper e três contratos reais. Voltar a consultar `F` só para `.py` derrubou os dois subcasos Markdown, vínculo exato e `*`, além dos dois de JSON. Remover literalmente a dispensa de `app/docs/` também derrubou os dois subcasos de Markdown sem leitor. Os métodos ensaiados passaram com a c8 intacta. A execução integral e os `14 failures / 4 errors` do pai são dados informados na pergunta, com reexecução independente [nao verificado]. `bin/suite_impacto_mapa.py:24,129–130`, `bin/suite_impacto.py:218–225`, `bin/tests/test_suite_impacto.py:242–270,347–365`.

**5. Forma e leitores da mudança.**

- **Delta.** Zero `try/except` novo, zero juiz de domínio novo e nenhuma das expressões de remendo da lei nas linhas adicionadas. `usa_executor_externo` é um predicado do gerador. O corpo do commit, inclusive sua linha `LEI-AKITA`, está [nao verificado]. O juiz da cópia rejeita `padrao=.` literal e aceita `padrao=n/a (instrumento)` para os três caminhos do anexo. `CLAUDE.md:11–16,57–71`, `bin/suite_impacto_mapa.py:86–99,129–130`, `bin/suite_impacto.py:214–225`, `bin/tests/test_suite_impacto.py:224–310,336–370,441–444`, `bin/tests/test_lei_akita.sh:150–153,337–365`.
- **Rota ativa.** `bin/suite.sh --volta` usa o seletor da raiz do próprio script, fixa `SUITE_IMPACTO_VOLTA=1` e filtra os módulos pela régua. `vizinhos_da_volta.py` abre a rota de impacto com `host=True`. A chamada direta sem a variável segue a rota legada, que exclui `app/docs/`. O seletor roda os selos da candidata antes de publicar a decisão. O wrapper de host chama o selo Python alterado, e a régua também enumera esse wrapper. `bin/suite.sh:37,256–283`, `bin/vizinhos_da_volta.py:27–40`, `bin/suite_impacto.py:258–281`, `bin/suite_impacto_host.sh:5–23,26–58`, `bin/tests/test_suite_impacto.sh:4`, `bin/regua.sh:134–145`.
- **Formato e outros consumidores.** O gerador importa `VERSAO` e grava o cabeçalho v4. Um mapa v3 leva à inteira, assim como um diff que inclua o próprio delta em `bin/`. Replay e estado importam a função `git` do seletor. A volta final explícita roda o gate de host antes da inteira. `bin/suite_impacto_mapa.py:16,190–198`, `bin/suite_impacto.py:18,34–41,93–100,194–212,263–275`, `bin/suite_impacto_replay.py:10`, `bin/suite_impacto_estado.py:9`, `bin/volta_intermediaria.sh:39–50`.

## 04/12 10:44 · sessao 5a9fd8931ba6 · - · - · origem=Ronald (tmux)

**Falso negativo reproduzido em memória.** Um teste sintético verde que executa `getattr(subprocess, 'check_output')(['cat', 'docs/' + 'privado.md'], text=True)` não recebe `F`. O executor não aparece como atributo AST e o caminho chega fragmentado. Alterar apenas esse `.md` produz recorte com o contrato global independente e omite o leitor. Um segundo caso produz o mesmo resultado ao adicionar um `.md` cuja ausência o teste exige via `Path.is_file()`. Passei pelo gerador, pelo parser e pelo decisor reais, com Git e sistema de arquivos simulados. `bin/suite_impacto_mapa.py:19–29`, `bin/suite_impacto_mapa.py:86–99`, `bin/suite_impacto_mapa.py:118–130`, `bin/suite_impacto.py:215–225`, `bin/suite_impacto.py:247–255`.

**Mutantes derrotados em memória.** Remover só `subprocess` da tabela, preservando os demais executores, produziu seis falhas de subcasos, duas diretas, uma via helper e três nos contratos reais. Restringir a consulta `F` a `.py` produziu quatro falhas, incluindo os dois vínculos do Markdown. Remover a dispensa `app/docs/` em si produziu duas falhas no selo de Markdown sem leitor. O código original passou nos métodos ensaiados. `bin/suite_impacto_mapa.py:24`, `bin/suite_impacto.py:218–222`, `bin/tests/test_suite_impacto.py:242–270`, `bin/tests/test_suite_impacto.py:347–365`.

A rota legada chamada diretamente, sem a variável, tem caso existente: uma mudança apenas em `app/docs/TICKETS.md` omite o selo que lê o rodapé. A porta normal `bin/suite.sh --volta` força a rota de impacto e a c8 gera `F *` para esse módulo. `bin/vizinhos_da_volta.py:27–40`, `bin/vizinhos_da_volta.py:126–141`, `bin/selos_globais_da_volta.txt:1–25`, `app/core/tests/test_selo_rodape_do_tickets.py:122–131`, `bin/suite.sh:271–283`.

O juiz de mensagem da cópia rejeita o valor literal `padrao=.` e aceita `padrao=n/a (instrumento)` para os três arquivos do delta. Corpo efetivo do commit [nao verificado]. `CLAUDE.md:57–65`, `bin/tests/test_lei_akita.sh:101–153`, `bin/tests/test_lei_akita.sh:337–365`.

## 04/12 10:44 · sessao c51ebef54094 · - · - · origem=Ronald (tmux)

No recorte estático de 2.509 módulos `test*.py` dos apps da régua, 47 chamam diretamente um executor externo e os 47 receberam `F *` no gerador c8. Entre eles, identifiquei 9 que leem fonte da cópia pelo próprio processo, incluindo três com `grep`, dois com linters, um com Python e três com Node. A descoberta efetiva da inteira verde está [nao verificado]. `bin/regua.sh:23`, `bin/suite_impacto_mapa.py:86–99`, `bin/suite_impacto_mapa.py:108–161`, `bin/suite_impacto_mapa.py:230–258`.

Os 9 são `app/chamados/tests/test_pushdp_assinatura.py:10`, `app/escala/tests/test_tripwire_fase_declarada.py:10`, `app/folha/tests/test_classificar_export.py:224`, `app/core/tests/test_contract_mypy.py:20`, `app/core/tests/test_contract_esmeril.py:20`, `app/core/tests/test_esteira_status_verdade.py:21`, `app/core/tests/test_sw_offline_fallback.py:23`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161` e `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566`.

Os 7 módulos da régua confirmados como leitores de Markdown da cópia também receberam `F *`. São `app/core/tests/test_selo_diagrama_do_codigo.py:51`, `app/core/tests/test_marca_cron15.py:90`, `app/core/tests/test_selo_rodape_do_tickets.py:127`, `app/core/tests/test_tripwire_sem_excecao.py:20`, `app/ponto/tests/test_guardas_par_relampago.py:37`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:255` e `app/pautas/tests/test_contract_vocabulario.py:38`. Três auxiliares manuais adicionais leem Markdown e ficam fora da descoberta padrão por nome, com `F *` quando fornecidos explicitamente. `app/chamados/tests/e4b_c4_verificar.py:209`, `app/folha/tests/_inventario_c3_mutantes.py:94`, `app/ponto/tests/par_relampago_mutantes.py:429–432`, `bin/suite_impacto_mapa.py:108–111`.

Fora do mapa da régua, confirmei nove leitores de Markdown em `mensageria/nucleo/tests`: `test_api_perguntar.py:107`, `test_copiloto.py:27`, `test_ia.py:37`, `test_ia_dura.py:27`, `test_procedimento.py:14`, `test_procedimento_responde_primeiro.py:69`, `test_procedimentos_no_prompt.py:37`, `test_prompt_gerado.py:23` e `test_repertorio.py:13`. O host também tem leitores próprios, como `bin/tests/test_baixa_diferida_host.sh:34` e `bin/tests/test_lei_akita.sh:97`. O total de leitores indiretos por todos os wrappers da cópia está [nao verificado]. `bin/regua.sh:23`, `bin/suite_impacto_host.sh:5–14`.

Há um contraexemplo concreto sintético para as duas classes. Um selo que carrega `subprocess` via `importlib.import_module()` e testa o resultado de `proc.run(['cat', '/app/docs/' + 'manual.md'], ...)` fica sem `F` se o restante do módulo e seus imports locais não introduzirem um vínculo. O import dinâmico escapa do reconhecimento AST e o caminho separado escapa do reconhecimento textual. Com `manual.md` alterado para invalidar a asserção, o seletor pode devolver os demais leitores ou globais e omitir o selo. `bin/suite_impacto_mapa.py:19–21`, `bin/suite_impacto_mapa.py:86–99`, `bin/suite_impacto_mapa.py:122–130`, `bin/suite_impacto.py:214–225`, `bin/suite_impacto.py:247–255`.

## 04/12 10:42 · sessao 162cb9910ec2 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**Cura do calendário aplicada na cópia. Duas falhas E4C ficam bloqueadas pela lei.** A triagem e a linha `LEI-AKITA` com `padrao=Clock Injection` estão no relatório. [r.md:1](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:1) [nao verificado]

- **Calendário.** O diff introduziu uma segunda leitura de batidas, células e vínculos na mesma requisição. A grade agora usa o mesmo corte inclusivo do D4, e as duas leituras reutilizam um único histórico. O anexo registrou 57 queries para teto 55. Os 284 ms eram informativos. O total SQL após a cura e a variação de tempo estão [nao verificado]. [Triagem no r.md:7](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:7) · [calendario.py:290](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/colaboradores/services/calendario.py:290)
- **E4C, casca e lote.** O diff mudou o resultado de X às 03h. O `assertEqual` confirma que o teste esperava `relogio` e recebeu `turno_aberto_relogio`. Pela L-073, a saída das 07h ainda está fora do corte às 03h e o turno segue aberto. Registrei `lei:` e preservei o teste. Retirar o corte fez o selo vizinho falhar por encerrar o turno antes da saída. [r.md:3](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:3) · [test_e4_carga_paridade.py:127](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_e4_carga_paridade.py:127) [nao verificado]

Na sonda em memória, a cura passou. O mutante que retira apenas `, ate=_agora` da chamada da grade voltou a carregar dois históricos e falhou nos dois instantes testados. Em `test_juiz_unico_eventos`, 45 de 46 testes passaram e um parou no import de `django.db`. O selo SQL e o E4C em Django estão [nao verificado]. [RED e execução no r.md:19](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:19) [nao verificado]

O commit ficou pendente por vedação expressa nas regras do construtor. [Regra do construtor:809](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/bin/codex_pergunta.sh:809) · [LEI-AKITA no r.md:29](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:29) [nao verificado]

## 04/12 10:41 · sessao 46563e6bd6e4 · - · - · origem=Ronald (tmux)

- A integração ativa passa por `bin/suite.sh:256-284`, que fixa `SUITE_IMPACTO_VOLTA=1` e executa o vizinho da raiz do próprio script (`bin/suite.sh:37`). O vizinho lê o mapa e chama `executar(..., host=True)` (`bin/vizinhos_da_volta.py:27-33`). A chamada direta sem a variável segue o seletor legado que exclui `app/docs/` (`bin/vizinhos_da_volta.py:35-40`).
- O seletor executa os selos da candidata e reconfere sua identidade antes de publicar o recorte ou `INTEIRA` (`bin/suite_impacto.py:258-281`). A bateria enumera `bin/tests/test_*.sh` da candidata (`bin/suite_impacto_host.sh:5-23,26-58`), inclusive o wrapper do selo alterado (`bin/tests/test_suite_impacto.sh:4`). A régua também enumera esses selos (`bin/regua.sh:134-145`). A volta final chama o gate antes de rodar a inteira (`bin/volta_intermediaria.sh:39-50`), assim como `suite.sh --volta` com motivo final (`bin/suite.sh:256-274`).
- O gerador importa a versão e grava o cabeçalho v4 (`bin/suite_impacto_mapa.py:16,190-198`). O mapa v3 produz `INTEIRA` (`bin/suite_impacto.py:18,34-41,194-197,263-275`), coberto em `bin/tests/test_suite_impacto.py:441-444`. O delta c8 pede inteira pela classe `bin/` quando entra no diff contra o mapa (`bin/suite_impacto.py:93-100,205-212`). Replay e estado importam `git` do seletor (`bin/suite_impacto_replay.py:10`, `bin/suite_impacto_estado.py:9`), e o gerador de estado chama esse leitor (`bin/gerar_estado.py:323-324`).
- No delta, zero `try/except` novos, nenhuma das expressões de remendo da lei e zero novos juízes de domínio. `usa_executor_externo` é o predicado novo na autoridade de geração do mapa (`CLAUDE.md:11-16,69-71`, `bin/suite_impacto_mapa.py:19-29,86-99,118-138`, `bin/suite_impacto.py:4-5,18,59-61,214-225`, `bin/tests/test_suite_impacto.py:224-310,336-370,441-444`).
- Linha LEI-AKITA real do commit e valor de `padrao=` [nao verificado]. A cópia fornecida não tem metadados Git [nao verificado no commit]. A linha é exigida no corpo (`CLAUDE.md:57-65`). Pelo juiz da cópia, `padrao=n/a (instrumento)` é admissível para o delta fornecido, inteiramente em `bin/` (`bin/tests/test_lei_akita.sh:150-153,337-355`).

## 04/12 10:41 · sessao 1e72d389946d · - · - · origem=Ronald (tmux)

- **Calendário.** A regressão vem do diff. A grade pede os turnos sem corte e o D4 pede os turnos com `ate=agora`, abrindo dois históricos na mesma carga. A sonda em memória executou os dois trechos reais e contou duas leituras na f5 e uma com `ate=_agora` também na grade. Retirar essa keyword restaura as duas leituras. O selo mede a contagem no segundo GET, com teto 55. Os 57 do anexo excedem esse teto. Os 284 ms são informativos. O total da base e o total após a cura seguem [nao verificado]. `colaboradores/services/calendario.py:281–291,680–685`, `ponto/status_dia.py:273–274`, `ponto/turnos.py:3002–3007,3039–3053,3168–3188`, `core/tests/test_selo_performance.py:257,340–358,409–418`.
- **Casca e lote de X.** O teste espera `relogio` e a f5 entrega `turno_aberto_relogio` às 03h nos dois caminhos. O corte introduzido no diff exclui a saída das 07h. A entrada já existe e mantém o turno aberto até a saída ou expiração. Reproduzi ambos os resultados em memória e confirmei que retirar o corte faz o selo de encerramento inclusivo falhar antes da saída, com os mutantes existentes da janela e da carga. Cabe `lei:` para o conflito entre o teste de paridade e o corte inclusivo. `ponto/tests/test_e4_carga_paridade.py:16–22,77,127–143`, `ponto/turnos.py:2075–2084,2115–2117,3002–3004,3184–3188`, `ponto/tests/test_juiz_unico_eventos.py:1033–1056`, `ponto/tests/juiz_unico_eventos_mutantes.py:201–209`.
- **Execução disponível.** Os três testes focados no corte passaram. O módulo completo executou 46 testes e encontrou um erro ambiental na importação de `django.db`. A execução dos módulos que exigem banco permanece [nao verificado]. `ponto/tests/test_juiz_unico_eventos.py:453,1033–1089`.

## 04/12 10:40 · sessao f129f63b952d · - · - · origem=Ronald (tmux)

As duas falhas E4C foram introduzidas no f4p2. A base julgava casca e lote com todos os turnos disponíveis, inclusive a saída das 07h. A f5 passa `ate=agora` e exclui essa saída da consulta às 03h. O teste compara `relogio` esperado com `turno_aberto_relogio` recebido. `cef444531:app/ponto/turnos.py:2169`, `cef444531:app/ponto/turnos.py:3131`, `ponto/turnos.py:2116`, `ponto/turnos.py:3002`, `ponto/turnos.py:3188`, `ponto/tests/test_e4_carga_paridade.py:127`.

`lei:` Às 03h, a saída das 07h ainda não integra o fato encerrado. A entrada das 19h mantém o turno vivo e a margem de quatro horas dá o motivo `turno_aberto_relogio`. A expectativa de X às 03h conflita com a lei e deve ficar intacta nesta volta. `docs/LEIS.md:100`, `ponto/turnos.py:1959`, `ponto/turnos.py:1992`, `ponto/turnos.py:2067`, `ponto/tests/test_juiz_unico_eventos.py:1033`.

A sonda em memória reproduziu o motivo às 03h nas duas portas. Retirar `ate=agora` de ambas restaurou `relogio`, mas os mutantes existentes produziram uma falha na janela e duas na carga/D4 por encerramento antecipado. O módulo vizinho rodou 46 testes, com 45 sucessos e um erro de importação de `django.db`. E4C com Django [nao verificado]. `ponto/tests/test_juiz_unico_eventos.py:81`, `ponto/tests/test_juiz_unico_eventos.py:453`, `ponto/tests/test_juiz_unico_eventos.py:1050`, `ponto/tests/test_juiz_unico_eventos.py:1056`.

## 04/12 10:32 · sessao 1298a3a5e570 · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: aplicar o prazo aos lançamentos restantes e provar os REDs por regra | onde: app/core/tests/test_smoke_retratar_1366.py:97

Os sete arquivos da cópia batem com os blobs do delta fornecido, e `bin/mao_unica.py` classifica os sete caminhos como **mão dupla**. A identidade do HEAD e da branch é [nao verificado]. O anexo registra GREEN `rc=0` e inteira `OK` com 18.813 testes, 95 skips e 46 falhas esperadas. `delta.diff:1`, `bin/mao_unica.py:220`, `red_placar.txt:1`, `inteira.txt:1`, `inteira.txt:2`.

### 1. Prazo por grupo e censo em `app/`

**Bloqueio 1.** Os quatro lançamentos do delta usam prazo por grupo. São três de 120 s, `abre()`, clique de feriado e clique de ausência, e um de 60 s, o selo Node com dublê CDP. Os caminhos Node passam pelo `spawn` do mesmo driver. O censo por chamadas de processo, executáveis e flags encontrou **28 outros lançamentos diretos de Chromium** com `subprocess.run(timeout=120)` e sem morte por grupo. `app/core/tests/test_smoke_chromium.py:115`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:154`, `app/core/tests/smoke_feriado_chromium.js:18`, `app/core/tests/test_smoke_retratar_1366.py:97`.

Os 28 pontos sem prazo por grupo, com os arquivos relativos à pasta indicada:

- `app/core/tests/` — `test_smoke_retratar_1366.py:97`, `test_selo_popover_acao.py:160`, `test_smoke_clique_console_sininho.py:75`, `test_smoke_clique_comunicado_criar.py:71`, `test_smoke_clique_comunicado_encerrar.py:72`, `test_smoke_clique_comunicado_confirmar.py:72`, `test_smoke_clique_quadro_setores_api.py:79`, `test_smoke_clique_ficha_usuario_acao.py:91`, `test_smoke_clique_ficha_setor_acao.py:91`, `test_smoke_clique_feriado_form.py:75`, `test_smoke_clique_excluir_feriado.py:77`, `test_smoke_clique_grupo_criar.py:78`, `test_smoke_clique_grupo_salvar.py:85`, `test_smoke_clique_ia_perguntar.py:89`, `test_smoke_clique_criar_usuario_ad.py:77`, `test_smoke_clique_criar_setor_ad.py:76`, `test_smoke_clique_sindicato_p5h.py:86`, `test_smoke_clique_vincular_setor_usuario.py:71`.
- `app/pautas/tests/` — `test_smoke_clique_pauta_lida.py:112`, `test_smoke_clique_pauta_feita.py:95`, `test_smoke_clique_pauta_cancelar.py:91`, `test_smoke_clique_pauta_escrever.py:110`.
- `app/escala/tests/` — `test_smoke_clique_wizard_preview.py:98`, `test_smoke_clique_folga_calendario.py:197`.
- `app/chamados/tests/` — `test_smoke_clique_regularizacao_criar.py:71`, `test_smoke_clique_regularizacao_add_item.py:78`, `test_smoke_clique_regularizacao_del_item.py:68`.
- `app/ponto/tests/` — `test_smoke_clique_tipo_ausencia.py:97`.

Há também dois lançamentos de Node para avaliar JS sem navegador, ambos com `subprocess.run(timeout=60)`. O `spawn` instrumentado do selo delega a chamada do driver ao dublê. `app/core/tests/test_ia_perguntar_rbac.py:210`, `app/core/tests/test_sw_offline_fallback.py:72`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:138`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:156`.

### 2. Morte do grupo e diagnóstico

- O helper cria sessão própria e, no prazo, envia `SIGKILL` ao grupo. O selo do neto exige o `AssertionError` com o cenário `neto com pipe`, a mensagem que o neto deixou no stdout e retorno em menos de 4 s. O neto tem um alarme próprio de 6 s, então apelar para esse alarme derruba o teste. O diagnóstico do neto usa o nome do cenário. O do filho CDP inclui PID e cenário se ele continuar vivo 1 s após `fim`. Descendentes que saiam do grupo no Chromium real são [nao verificado]. `app/core/tests/smoke_processo.py:12`, `app/core/tests/smoke_processo.py:20`, `app/core/tests/smoke_processo.py:30`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:25`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:33`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:123`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:162`.
- O driver publica uma vez, envia `SIGTERM` ao filho e ignora novos dados CDP após o veredito. Antes de `fim`, o erro CDP vira `motivo`, que os leitores de feriado e ausência verificam. O `abre()` direto lê DOM e erros de console e descarta o código de saída. `app/core/tests/smoke_feriado_chromium.js:37`, `app/core/tests/smoke_feriado_chromium.js:47`, `app/core/tests/smoke_feriado_chromium.js:56`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:577`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:165`, `app/core/tests/test_smoke_chromium.py:123`.
- **Zero `try/except` novos.** Há um `try/finally` para cancelar e juntar o timer e um `suppress(ProcessLookupError)` para a corrida em que o grupo já acabou. O helper marca a expiração antes do sinal e ainda acusa o prazo nesse caso. As duas chamadas `.catch(...)` acrescentadas no JS encaminham erros a `falha`. `app/core/tests/smoke_processo.py:16`, `app/core/tests/smoke_processo.py:24`, `app/core/tests/smoke_processo.py:30`, `app/core/tests/smoke_feriado_chromium.js:80`, `app/core/tests/smoke_feriado_chromium.js:141`.

### 3. RED e mutantes

**Bloqueio 2.** O placar mostra 13 falhas em `MUT_SEM_KILL` e uma em `MUT_KILL_SO_FILHO`, a do neto com stdout aberto. Entre os 16 casos do selo, os dois `saida-prematura` ficam fora das falhas listadas de `MUT_SEM_KILL`, assim como o caso do neto. Nos dois primeiros, o dublê já saiu com código 7 antes de `fim`, então retirar o sinal do driver não afeta o contrato exercitado. O código exato dos mutantes e as asserções que produziram as 13 falhas são [nao verificado]. `red_placar.txt:2`, `red_placar.txt:16`, `red_placar.txt:17`, `app/core/tests/chromium_cdp_de_teste.py:57`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:39`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:182`.

Há uma lacuna demonstrável por leitura. Se retirar só o tratamento de `Page.navigate.result.errorText`, os casos do selo continuam com as mesmas entradas, pois o dublê só devolve `result: {}` para navegação ou retém essa resposta. Também falta entregar um erro Fetch depois de um **`fim` de sucesso**. O caso `erro-cdp-leitura-posterior` entrega o erro depois de `pronto`, mas antes da confirmação de navegação e, portanto, antes de `fim`. A execução desses mutantes específicos é [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:64`, `app/core/tests/smoke_feriado_chromium.js:82`, `app/core/tests/chromium_cdp_de_teste.py:47`, `app/core/tests/chromium_cdp_de_teste.py:62`, `app/core/tests/chromium_cdp_de_teste.py:90`.

### 4. Relógio e imports

Apliquei o detector do selo aos seis Python do delta e obtive zero ocorrências. O teste novo mede duração com `monotonic()` e usa `sleep` e alarmes para controlar o dublê. A leitura estática encontrou zero imports sem referência nos seis Python. A execução direta do Ruff é [nao verificado]. `app/core/tests/test_selo_teste_sem_relogio.py:24`, `app/core/tests/test_selo_teste_sem_relogio.py:32`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:19`, `app/ruff.toml:5`, `app/core/tests/test_contract_esmeril.py:22`.

### 5. Leitores

- `chromium_cdp_de_teste.py` é executado pelo selo de encerramento e também entra como texto no censo de portas pelo glob `*chromium*.py`. O selo passa o cenário no ambiente e o dublê usa os descritores 3 e 4 do driver. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:154`, `app/core/tests/chromium_cdp_de_teste.py:97`, `app/core/portas_da_tela.py:74`.
- `smoke_processo.py` tem quatro importadores funcionais, `test_smoke_chromium.py`, clique de ausência, clique de feriado e o selo de encerramento. O retorno preserva `returncode`, `stdout` e `stderr` para esses leitores. `app/core/tests/test_smoke_chromium.py:49`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:16`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:20`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:10`, `app/core/tests/smoke_processo.py:35`.
- `smoke_feriado_chromium.js` é executado pelos dois smokes de clique via `CHROMIUM_JS` e lido e compilado pelo selo. A leitura encontrou argumentos e formato do veredito compatíveis nesses chamadores. O único chamador encontrado de `_mede` do feriado já passa `cenario=`. O anexo da inteira dá o resultado agregado, e a execução individual de cada leitor é [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:34`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:763`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:149`, `app/core/tests/smoke_feriado_chromium.js:10`, `app/core/tests/smoke_feriado_chromium.js:39`, `inteira.txt:2`.

## 04/12 10:32 · sessao f39fa462183a · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir a suíte e o RED-CERTO, opus verificar a c8 | onde: bin/suite_impacto_mapa.py:86, bin/suite_impacto.py:218, bin/tests/test_suite_impacto.py:242

- O gerador atribui `F *` a módulos que usam executores externos diretamente ou pelo fecho de imports locais. Os três contratos citados no anexo ganharam `F *` na sonda da cópia. `bin/suite_impacto_mapa.py:86` `bin/suite_impacto_mapa.py:129` `bin/tests/test_suite_impacto.py:264`
- O seletor consulta `F` exato e `F *` para arquivos do `app/`, inclusive Markdown. Na sonda com diff simulado e vínculos gerados da cópia, `app/docs/MAPA-JUIZES.md` selecionou `ponto.tests.test_guardas_par_relampago`. O mapa passou a `impacto-v4` para que mapas sem esses vínculos peçam `INTEIRA`. `bin/suite_impacto.py:18` `bin/suite_impacto.py:39` `bin/suite_impacto.py:218` `app/ponto/tests/test_guardas_par_relampago.py:37`

**RED local.** Os nove métodos dirigidos deram **15 falhas de asserção e zero erros** na base. Com a cura, passaram os **33 métodos** exercitados do mapa e do seletor. A fixture de ciclo e os controles da dispensa já existente passaram na base e falharam com seus mutantes. `bin/tests/test_suite_impacto.py:242` `bin/tests/test_suite_impacto.py:293` `bin/tests/test_suite_impacto.py:347` `bin/tests/test_suite_impacto.py:441`

| Mutação em memória | Falhas |
|---|---:|
| Retirar a detecção de executores externos. `bin/tests/test_suite_impacto.py:242` `bin/tests/test_suite_impacto.py:264` | 7 |
| Detectar executores só nos módulos de entrada, ignorando helpers. `bin/tests/test_suite_impacto.py:255` | 1 |
| Restringir a geração de `F` exato a `.py`. `bin/tests/test_suite_impacto.py:303` | 1 |
| Restringir a leitura de `F` exato a `.py`. `bin/tests/test_suite_impacto.py:347` | 2 |
| Restringir a seleção por `F` exato a Python. `bin/tests/test_suite_impacto.py:347` | 2 |
| Restringir a seleção por `F *` a Python. `bin/tests/test_suite_impacto.py:347` | 2 |
| Retirar a dispensa de `app/docs/` sem leitor. `bin/tests/test_suite_impacto.py:357` | 2 |
| Dispensar todo arquivo não Python, inclusive fora de `app/docs/` e sem leitor. `bin/tests/test_suite_impacto.py:367` | 1 |
| Descartar arestas para módulos já visitados. A fixture usa duas entradas e uma fonte distinta em cada lado do ciclo. `bin/tests/test_suite_impacto.py:293` | 1 |
| Voltar a aceitar `impacto-v3`. `bin/tests/test_suite_impacto.py:441` | 1 |

O commit ficou pendente pela proibição expressa no brief. Certificação integral e publicação do mapa na pista [nao verificado]. [nao verificado]

`LEI-AKITA: origem=bin/suite_impacto_mapa.py:86 e bin/suite_impacto.py:218, testemunha=app/escala/tests/test_tripwire_fase_declarada.py:10 e app/ponto/tests/test_guardas_par_relampago.py:37, RED=bin/tests/test_suite_impacto.py:242, :255, :293, :347, :357, quem-mais-le=bin/vizinhos_da_volta.py:33 e bin/volta_intermediaria.sh:41, juizes novos=0, padrao=n/a (instrumento)`

_10227 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
