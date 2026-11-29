# CODEX-ESTADO

> Ultima resposta processada: **29/11/2026 18:27** · publicado em **29/11/2026 18:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/11 18:27 · sessao 8d5f3bb46515 · PISTA3-CHROMIUM-SAI · verificador · origem=Code

**BLOQUEIA a c2.** O lançador valida sessão e contexto, mas um segundo documento no mesmo frame e na mesma URL ainda pode publicar `pronto` e `larguraViewport`. O encerramento mudou no caminho exercitado pela c1. A cura do `TimeoutExpired` continua [nao verificado]. (`L:76–109`, `L:142–174`, `L:177–190`, `falhas.txt:27`)

Referências de arquivo usadas abaixo:

- `L` — [smoke_feriado_chromium.js](/home/ronald/codex_ws/4b088e87b0a418029b56a9a3bd08bae64b0cae01/app/core/tests/smoke_feriado_chromium.js)
- `C` — [smoke_feriado_chromium_controlado.js](/home/ronald/codex_ws/4b088e87b0a418029b56a9a3bd08bae64b0cae01/app/core/tests/smoke_feriado_chromium_controlado.js)
- `T` — [test_smoke_feriado_chromium.py](/home/ronald/codex_ws/4b088e87b0a418029b56a9a3bd08bae64b0cae01/app/core/tests/test_smoke_feriado_chromium.py)
- `F` — [test_smoke_clique_feriado_vira_trabalho.py](/home/ronald/codex_ws/4b088e87b0a418029b56a9a3bd08bae64b0cae01/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py)
- `A` — [test_smoke_clique_ausencia_efeito.py](/home/ronald/codex_ws/4b088e87b0a418029b56a9a3bd08bae64b0cae01/app/core/tests/test_smoke_clique_ausencia_efeito.py)

### (a) BLOQUEIA — identidade do documento

- Os **eventos** passam pela sessão anexada, e `smokeRegistra` só entra pelo ID do contexto default que o lançador guardou para o frame principal. Já as **respostas a comandos** são consumidas por `id` antes do filtro de sessão. Uma resposta com ID pendente e `sessionId` divergente ainda resolve ou rejeita o comando. Emissão desse quadro pelo Chromium real [nao verificado]. (`L:69–90`, `L:101–109`, `L:112–116`, `L:142–147`)
- **Caminho que publica de outro documento.** Um novo contexto default no mesmo frame substitui `contextoPrincipal` e zera `urlDocumento`. Se esse outro documento carregar a mesma `urlInicial`, o script instalado para novos documentos informa a mesma URL e `leBinding` aceita sua medição. Na recarga, qualquer contexto posterior do frame principal com `urlDaRecarga` satisfaz a mesma guarda depois que o primeiro GET correspondente arma `recargaSolicitada`. O lançador lê da resposta de `Page.navigate` apenas `errorText`, e o GET arma a flag antes de servir o documento, inclusive antes de decidir entre 200 e 404. Ocorrência no recorte ou na pista [nao verificado]. (`L:78–88`, `L:101–109`, `L:120–139`, `L:153–157`, `L:172–174`)
- O consumidor real da recarga é o smoke de ausência. Ele muda a URL do documento inicial com `history.replaceState`, aciona o formulário e espera um novo documento na URL da lista. Registrar a URL antes dos scripts preserva a distinção nesse fluxo. O teste controlado de “outro documento” usa `about:blank`, e o de recarga troca ao mesmo tempo o ID do contexto e a URL. Falta o caso de dois documentos com a mesma URL. (`A:35–47`, `A:59–89`, `A:148–192`, `app/templates/ponto/ausencias.html:257–268`, `L:153–157`, `C:43–63`, `T:59–69`)

### (b) BLOQUEIA — cura do timeout da c1 em aberto

- **A c2 toca o caminho da falha.** O recorte mostra que o `subprocess.run` da c1 esgotou 10 s. A c2 dá tratamento às rejeições de ambos os comandos Fetch pendentes, marca `encerrando` antes de `kill()` e testa um filho que responde à navegação, deixa os dois Fetch pendentes e sai ao receber `SIGTERM`. Isso cobre o encerramento com rejeições pendentes sob `--unhandled-rejections=strict`. A etapa em que a c1 travou, a causa do timeout e a passagem da c2 na pista estão [nao verificado]. (`falhas.txt:12–27`, `L:41–63`, `L:91–96`, `L:177–190`, `C:68–88`, `T:19–43`)
- **O teto de 10 s é do teste controlado.** Ele já aparece na falha da c1 e continua na c2. Na comparação com o main fornecida, `T` é arquivo novo. O smoke real mantém **120 s** no Python e o lançador mantém **30 s** para esperar `fim`. Esses 30 s começam após a configuração CDP, e `mede()` ainda aguarda a resposta de `Page.navigate` antes de devolver `resultado`. As três esperas CDP acrescentadas ficam antes do prazo interno. A possibilidade de o Python ainda atingir o teto externo permanece. (`falhas.txt:27`, `diff.patch`, cabeçalhos de `T` e hunks de `L` e `F`, `T:19–24`, `F:598–610`, `L:142–174`) [nao verificado]

### (c) BLOQUEIA — mordida parcial

Leitura estática dos contrafactuais. Execução da c2 e dos mutantes [nao verificado].

| RED | O que a asserção pega |
|---|---|
| Fetch pendente no encerramento | Retirar o tratamento das rejeições deixa as duas Promises expostas a `--unhandled-rejections=strict`. O teste também exige um JSON completo, `SIGTERM` e a ordem `finally`, `exit`, com dois IDs pendentes. Tirar só a guarda do `catch` contra `encerrando` pode continuar verde, pois o `fim` já foi consumido e `falha()` já limpou o mapa no `exit`. (`L:41–63`, `L:91–96`, `L:163–190`, `C:68–88`, `T:19–43`) | [nao verificado]
| Saída zero antes de `pronto` | Tirar a atribuição de `process.exitCode = 1` quebra a expectativa de retorno 1. O filho controlado sai no `Page.navigate`, antes de emitir as medidas. (`L:60–62`, `L:172–185`, `C:81–86`, `T:45–51`) |
| Outra sessão, outro contexto, outro documento, recarga | Retirar respectivamente o filtro de sessão, a igualdade do contexto, a comparação de URL ou o veto ao `pronto` inicial permite que o quadro com largura **999** vença o quadro de **1366**. A fixture só emite contextos com `isDefault: true`, só pausa Fetch no frame principal e nunca emite `executionContextsCleared` ou `executionContextDestroyed`. Essas guardas, e o documento concorrente com a mesma URL, ficam sem RED dedicado. (`C:25–65`, `C:73–89`, `L:76–109`, `L:120–126`, `T:53–69`) |
| Motivo no JSON, medidas antes do motivo, `pronto` booleano | Os três testes do verificador isolam o motivo errado com a frase esperada no console, as chaves ausentes e `pronto: 1`. Tirar a conferência correspondente faz faltar a exceção esperada ou muda sua mensagem. O caso `drawer-fechado` é exercitado pelo smoke real. (`F:527–547`, `F:637–638`, `F:801–833`) | [nao verificado]
| `gatilho-ausente`, `drawer-fechado`, `excecao-na-medicao` | Tirar a remoção do `summary`, o fechamento forçado ou o `throw` tira a evidência que o respectivo teste exige. Com o mutante, cada controle exige motivo exato e medidas da etapa alcançada, incluindo a largura. (`F:120–130`, `F:252–268`, `F:319–325`, `F:340–362`, `F:516–520`, `F:634–650`, `F:757–765`) | [nao verificado]
| `painel-recortado`, `viewport-do-host`, `drawer-sem-z-index-no-cabecalho`, `painel-sobre-gatilho` | Os quatro controles exigem divergência e a assinatura correspondente. Os mutantes aplicam `clip-path`, pedem 1365, removem o `z-index` inline ou sobrepõem o painel. O efeito geométrico exato de cada mutante no Chromium está [nao verificado]. O comparador permite outras divergências junto da assinatura esperada. (`F:72–82`, `F:220–249`, `F:412–428`, `F:527–547`, `F:598–603`, `F:625–655`) |

### (d) SEM ACHADO de segundo escritor de negócio — mapa de escrita e leitura

No diff, `confere_medidas` é o verificador do ensaio. O anexo de juízes remete a autoridade de domínio ao registro vivo. (`F:527–547`, `F:796–798`, `app/docs/JUIZES.md:7–15`)

| Campo ou variável | Quem escreve → quem lê |
|---|---|
| `executavel`, `caminho`, `largura`, `arquivoRespostas`, `urlRecarga` | Chamadores Python montam o `argv`; `L` extrai e usa para spawn, resolução de página, emulação e recarga. `respostas` vem do JSON preparado pelos chamadores. `origem`, `caminhoPagina`, `urlInicial`, `urlDaRecarga` e `tipos` são calculados no lançador e lidos na navegação, na triagem de bindings ou no Fetch. (`T:19–24`, `F:598–609`, `A:148–163`, `L:10–25`, `L:101–149`, `L:158–172`) |
| Pipe, `id`, `method`, `params`, `sessionId`, `result`, `error.message` | `comando` incrementa `proximoId`, grava `pendentes[id] = {resolve, reject, method, enviadoEm}` e escreve no fd 3. O filho responde no fd 4, explicitamente em `C`. O receptor usa `buffer` para recompor os quadros, localiza e apaga a pendência, resolve `result` ou rejeita `error.message`. `falha` rejeita e limpa as restantes. (`L:25–44`, `L:65–77`, `L:112–117`, `C:19–23`, `C:73–89`) |
| `targetId`, `flatten`, `sessao`, `frameTree.frame.id`, `framePrincipal`, `width`, `height`, `deviceScaleFactor`, `mobile`, `errorText` | `L` envia a criação, `targetId` no attach, `flatten`, os parâmetros da emulação e `url` na navegação. As respostas CDP fornecem `targetId`, `sessionId`, `frameTree` e `errorText`; `C` preenche as três respostas de setup e devolve `{}` na navegação. `mede()` guarda `sessao` e `framePrincipal`; filtros de evento, contexto e Fetch os leem. (`L:76–86`, `L:120–126`, `L:142–174`, `C:8–15`, `C:77–88`) |
| `context.id`, `auxData.isDefault`, `auxData.frameId`, `executionContextId`, `name`, `payload`, `contextoPrincipal`, `urlDocumento`, `naRecarga` | Eventos CDP entregam contexto e binding; `C` os fabrica. `L` atualiza ou limpa o contexto e zera a URL em eventos de ciclo de vida. O script registrado escreve o `location.href` em `smokeDocumento`; as sondas escrevem o JSON em `smokeRegistra`; `leBinding` lê esses campos e calcula `naRecarga`. (`L:76–109`, `L:151–157`, `C:32–65`, `F:42–57`, `F:139–145`, `A:35–47`) |
| Fetch `requestId`, `request.url`, `request.method`, `resourceType`, `frameId`, `recargaSolicitada` | `Fetch.requestPaused` entrega os campos; `C` os escreve nos quadros sintéticos. `responde` lê os campos, calcula `url`, `rota`, `arquivo`, `serveArquivo`, `temResposta`, `tipo` e `conteudo`, e escreve `recargaSolicitada`. `leBinding` e o prazo leem a flag. `responde` envia `errorReason` ou `responseCode`, `responseHeaders[].{name,value}` e `body`; o filho real recebe pelo fd 3 e o controlado deixa esses comandos sem resposta. (`L:91–96`, `L:101–109`, `L:120–139`, `L:158–169`, `C:25–29`, `C:73–86`) |
| `ultima`, `medidas`, `pronto`, `etapa`, `motivo`, `errosConsole`, `inicio` | `F` escreve o estado pela sonda e pelo coletor de console; `A` escreve `pronto`, `etapa` e `inicio`, este vindo de `sessionStorage`; `C` escreve seu veredito sintético. `L` inicializa `ultima`, substitui pela medição aceita e pode acrescentar `motivo` no caminho de falha ou prazo. `leBinding` lê `pronto`, o prazo lê `pronto` e `inicio`, e `falha`/`leBinding` emitem `fim` para `resultado`. O stdout vai aos três leitores Python. (`F:42–57`, `F:139–145`, `F:516–547`, `A:35–47`, `A:73–76`, `A:165–192`, `C:6–16`, `L:28–48`, `L:101–109`, `L:163–185`, `T:27–69`) |
| Medidas do feriado | A sonda escreve `larguraViewport`, `drawerAberto`, `fichaReal`, presença de campo/form/summary, `rotulo`, `gatilhoVisivel` e `fechadoAntes`. Escreve ainda os campos de histórico, cabeçalho, geometria, clique, formulário, foco, rolagem e fechamento. `registra` serializa o objeto inteiro; `esperado` escolhe as chaves de cada cenário; `confere_medidas` lê o subconjunto e, nos RED geométricos, inspeciona também o restante via `repr`. (`F:139–145`, `F:158–249`, `F:252–377`, `F:380–510`, `F:527–547`, `F:694–765`) |
| Medidas da ausência | A sonda escreve `url`, `efeito`, `chips`, `aprovadas`, `chipAtivo`, `vazia`, `painelAberto` e `tipoNoPainel`, além de `inicio.{efeito,tipo,data,hx}`. `L` transporta o objeto e usa `inicio` no prazo. `_salva_pelo_painel` e os dois testes leem os campos. (`A:28–47`, `A:66–89`, `A:165–192`, `L:163–181`) | [nao verificado]
| Diagnóstico e encerramento | `comando` grava `enviadoEm`; `exit` lê `agora`, calcula `idadeMs`, usa `codigo`/`sinal`, grava `erroDeSaida` e pode gravar `process.exitCode`. Os dois ramos de `mede().then` gravam `motivoFim`; `finally` lê e grava `encerrando`; os eventos, `falha` e o `catch` leem a flag. `diagnostico` escreve `evento`, `etapa` e os campos do evento no stderr; `T` lê `finally`, `exit`, `motivo`, `codigo` e `pendentes[].{id,method,idadeMs}`. `F` lê retorno, stdout e as linhas `:ERROR:CONSOLE` do stderr. (`L:37–63`, `L:76–96`, `L:112–116`, `L:177–190`, `T:27–51`, `F:608–614`) |
| Controles dos testes | `T` escreve a variável de ambiente `SMOKE_CDP_CENARIO`; `C` lê em `cenario` e seleciona quadros. `C` grava `bindings`, `scriptDeDocumento` e seu `buffer`, e os lê ao filtrar/emoldurar o lote. Em `F`, os testes passam `mutante`, `local_controle`, `motivo_esperado` e `divergencia_esperada`; `_testa_cenarios` escolhe `esperado`, `mede_ficha` e `respostas_htmx` e escreve o JSON `feriado-smoke`, lido pela sonda. `_mede` devolve `veredito` e `erros`; `confere_medidas` lê e deriva `incompleta`, `observado`, `diagnostico` e `medidas_geometricas`. Os três testes puros constroem seus próprios `medidas` e `erros`. (`T:19–24`, `T:53–69`, `C:6–19`, `C:43–65`, `C:73–88`, `F:136–138`, `F:527–547`, `F:598–614`, `F:616–659`, `F:750–833`) | [nao verificado]

### (e) FILA — tratamento, relógio, fallback, asserções e teto

- **Tratamento de exceção.** A c2 aplica o `catch` a todo Fetch. Durante a execução, a rejeição chama `falha`; no encerramento, a rejeição já registrada pelo `exit` é suprimida e as demais saem como diagnóstico. O `catch` cobre rejeições da Promise. Uma exceção síncrona em `new URL` ou na leitura do arquivo ocorre antes de `responde` devolver a Promise. (`L:51–64`, `L:91–96`, `L:120–139`)
- **Relógio e teto.** Os novos `performance.now()` ficam nas bordas de envio e saída e só alimentam `idadeMs`. Os tetos existentes permanecem em 30 s no lançador e 120 s no smoke real, e o controlado usa os mesmos 10 s observados na c1. (`L:52–58`, `L:112–116`, `L:162–174`, `F:608–610`, `T:19–24`, `falhas.txt:27`)
- **Fallback.** O ramo já existente pode devolver a lista antiga com `pronto` falso quando falta o GET e há `inicio`. O smoke de ausência ainda exige o efeito da lista recarregada e `pronto is True`. O novo texto `recarga não observada` entra no diagnóstico do `finally`; o stdout conserva a medição devolvida. A fixture também responde `{}` aos comandos sem resposta específica, o que limita a verificação dos parâmetros do CDP. (`L:163–189`, `A:165–192`, `C:77–88`)
- **Asserções.** O caminho positivo ganha presença das chaves e tipos de `etapa` e `errosConsole`, além de conservar igualdade, motivo e console limpo. Os RED geométricos passam a exigir motivo e console válidos e a buscar a assinatura no JSON observado. Fica em **FILA** a precisão desses RED, pois o comparador aceita divergências adicionais e busca a assinatura no `repr` do conjunto de medidas. (`F:527–547`, `F:625–655`, `diff.patch`, hunk de substituição de `_confere_medidas`)

## 29/11 18:22 · sessao 2c07e5c138dd · PISTA3-CHROMIUM-SAI · construtor · origem=Code

A c2 confere o `sessionId` do alvo criado, o `executionContextId` do frame principal e a URL registrada na criação do documento. No smoke de ausência, o GET continua obrigatório e o `pronto` precisa vir do documento recarregado. O juiz do feriado exige `pronto is True`, confere as medidas da etapa e só então compara o campo `motivo` do JSON. [smoke_feriado_chromium.js:76](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:76) · [smoke_feriado_chromium.js:101](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:101) · [test_smoke_clique_feriado_vira_trabalho.py:527](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527)

### RED → mutante

No modelo V8 com pipes simulados, os quatro quadros indevidos tinham `pronto: true` e largura `999`. A c1 e cada mutante publicaram `999`. A c2 publicou `1366`. No juiz Python isolado, os três testes passaram na c2 e falharam ao usar o juiz e o regex da c1. [Filho controlado:43](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:43) · [Testes CDP:53](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:53) · [Testes do juiz:801](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:801) [nao verificado]

| RED | Mutante que o teste derruba | [nao verificado]
|---|---|
| Outra sessão, com o mesmo ID de contexto | Retirar `mensagem.sessionId !== sessao`. [Lançador:76](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:76) |
| Outro contexto, na mesma sessão | Retirar `executionContextId !== contextoPrincipal`. [Lançador:102](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:102) |
| `about:blank` no frame principal | Retirar a guarda da URL do documento e manter a guarda do nome do binding. [Lançador:105](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:105) |
| `pronto` do documento antigo após o GET | Retirar a guarda que exige o documento da recarga para concluir. [Lançador:107](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:107) |
| Frase esperada só no console, nos dois MORDE | Trocar a igualdade de `medidas['motivo']` por regex no diagnóstico inteiro. A rejeição muda de motivo incorreto para erro de console, e o RED exige a primeira. [Teste:807](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:807) | [nao verificado]
| JSON parcial, nos dois MORDE | Remover a verificação das medidas ou antecipar a leitura do motivo. O teste exige `Medição incompleta` inclusive quando o JSON também traz motivo incorreto. [Teste:816](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:816) | [nao verificado]
| `pronto: 1`, nos dois MORDE | Trocar `assertIs(..., True)` por `assertTrue(...)`. [Teste:827](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:827) | [nao verificado]

### Arquivos tocados e fluxo dos dados

- A sonda do feriado chama `smokeRegistra` com as medidas e o `motivo`. O Python captura o stdout, decodifica o JSON e lê `medidas['motivo']` depois das medidas. [test_smoke_clique_feriado_vira_trabalho.py:141](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:141) · [Captura:608](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:608) · [Juiz:527](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527)
- O Node instala os bindings, lê os quadros do fd 4 e publica o JSON no stdout. Em falha do instrumento, o próprio Node escreve o `motivo`. [smoke_feriado_chromium.js:65](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:65) · [Bindings:142](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:142) · [Saída:177](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:177)
- O filho controlado escreve os quadros `Runtime.bindingCalled` no fd 4. O teste Python lê rc, JSON e stderr do lançador. [smoke_feriado_chromium_controlado.js:21](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:21) · [test_smoke_feriado_chromium.py:19](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:19) [nao verificado]
- A sonda da ausência também chama `smokeRegistra`. Seu teste Python lê o JSON, cobra `motivo` nulo e verifica a URL e as medidas. [test_smoke_clique_ausencia_efeito.py:35](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:35) · [Leitura:161](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:161) [nao verificado]

### Roteiro com Node real

Rode o Bash a partir de `app` no container de teste. Se o container não tiver Git ou os objetos da cópia, exporte o blob na cópia com `git show c8fe9d364:app/core/tests/smoke_feriado_chromium.js > pista3-base-c8fe9d364.js` e passe o caminho desse arquivo como primeiro argumento. O roteiro confere o hash do blob e roda o caso Fetch nas três árvores, seguido pelo módulo completo na cura. [Contrato do teste:19](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:19)

```bash
set -euo pipefail
export PYTHONDONTWRITEBYTECODE=1
p=core/tests
js=smoke_feriado_chromium.js
cdp=smoke_feriado_chromium_controlado.js
teste=test_smoke_feriado_chromium [nao verificado]
caso=SmokeFeriadoChromiumTest.test_fetch_pendente_no_encerramento_preserva_um_unico_veredito
raiz=$(mktemp -d ./pista3-red.XXXXXXXX)
trap 'rm -rf -- "$raiz"' EXIT

for arvore in base cura mutante; do
  mkdir "$raiz/$arvore"
  cp -p "$p/$cdp" "$p/$teste.py" "$raiz/$arvore/" [nao verificado]
done
if [[ $# -gt 0 ]]; then
  cp "$1" "$raiz/base/$js"
else
  git show "c8fe9d364:app/$p/$js" >"$raiz/base/$js"
fi
cp "$p/$js" "$raiz/cura/$js"
cp "$p/$js" "$raiz/mutante/$js"
python3 - "$raiz/base/$js" "$raiz/mutante/$js" <<'PY'
from hashlib import sha1
from pathlib import Path
import sys

base, mutante = map(Path, sys.argv[1:])
blob = base.read_bytes()
assert sha1(f'blob {len(blob)}\0'.encode() + blob).hexdigest() == '2016d65084114ab9fe44250009ecefdc9bc33c77'
src = mutante.read_text()
antes = 'responde(params, sessao).catch(erro => {'
depois = 'const resposta = responde(params, sessao);\n      if (urlRecarga) resposta.catch(erro => {'
assert src.count(antes) == 1
mutante.write_text(src.replace(antes, depois, 1))
PY

for arvore in base cura mutante; do
  (
    cd "$raiz/$arvore"
    teste_rc=0
    python3 -m unittest "$teste.$caso" || teste_rc=$? [nao verificado]
    node_rc=0
    SMOKE_CDP_CENARIO=normal timeout -k 2s 10s node --unhandled-rejections=strict \
      "$js" "$PWD/$cdp" p.html 1366 /dev/stdin \
      >stdout.json 2>stderr.log <<<'{"/p.html":"<html></html>"}' || node_rc=$?
    printf '%s unittest=%s node=%s\n' "$arvore" "$teste_rc" "$node_rc"
    cat stdout.json
    printf '\n'
    cat stderr.log >&2
    python3 - "$arvore" "$teste_rc" "$node_rc" <<'PY'
import json
import sys
from pathlib import Path
from test_smoke_feriado_chromium import MEDIDAS

esperado = 0 if sys.argv[1] == 'cura' else 1
assert [int(rc) for rc in sys.argv[2:]] == [esperado, esperado]
assert json.loads(Path('stdout.json').read_text()) == MEDIDAS
stderr = Path('stderr.log').read_text()
assert 'CDP controlado recebeu SIGTERM' in stderr
assert ('Error: Chromium encerrou (0)' in stderr) == bool(esperado)
PY
  )
done
(cd "$raiz/cura" && python3 -m unittest "$teste") [nao verificado]
```

| Árvore | Saída esperada com Node real [nao verificado] |
|---|---|
| `c8fe9d364` | `unittest=1 node=1`, JSON único intacto e rejeição solta `Error: Chromium encerrou (0)` no stderr. |
| Cura c2 sobre c1 | `unittest=0 node=0`, mesmo JSON e diagnóstico dos dois Fetch pendentes no stderr. |
| Mutante `.catch()` sob `if (urlRecarga)` | `unittest=1 node=1`, mesmo JSON intacto e a mesma rejeição solta no stderr. |

A sintaxe Python, JS e Bash, a preparação das três árvores e `git diff --check` passaram localmente. O diff acrescenta **0 `except`, 0 `try/catch` e 0 `.catch()` vazio**. Node real, Chromium real, pista e certificação pelo Code e pelo opus seguem [nao verificado]. [Tratamento Fetch:91](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:91) · [RED-CERTO](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/docs/PROMPTS.md:3225)

## 29/11 18:18 · sessao a2c7ba3eb81e · SUITE-POR-IMPACTO · verificador · origem=Code

**c1 BLOQUEIA.** A volta pode omitir um teste afetado e ainda devolver um recorte. O leitor também aceita um mapa com universo incompleto, e a execução dos selos de host pode cair na árvore da porta ou aprovar zero selos. `bin/suite_impacto.py:62–69,176–198` · `bin/suite.sh:339–343` · `bin/regua.sh:7–22`

### (a) BLOQUEIA — falso negativo na volta

| Classe | O que acontece |
|---|---|
| Import dinâmico | Um import alterado no corpo de função pode passar pela comparação AST, que esvazia esses corpos. A captura de leituras descarta frames de `importlib`. Se o arquivo já tiver ligação com algum teste, a ausência de outro não força a inteira nem ganha motivo. `bin/suite_impacto.py:129–135,183–198` · `bin/suite_impacto_contexto.py:29–43` |
| Template, fixture, migration, settings | Vão à `INTEIRA` com classe e caminho quando casam as regras. Template é `templates/` ou `.html`, fixture é `fixtures/` ou prefixo `fixture_`/`_fixture`, migration é o segmento `migrations` e settings casa `settings/`, `settings.py` ou prefixo `settings_`. Caminhos fora dessas convenções seguem o filtro geral. `bin/suite_impacto.py:95–111,163–168,192–198` |
| JS | Sob `static/`, vai à `INTEIRA` com motivo `static`. Fora de `static/`, pode virar recorte com uma ligação ou inteira se faltar toda ligação. Há JS fora de `static/` executado via Node no smoke, e a captura só observa `open` no processo Python instrumentado. A volta chama apenas o modo de selos da régua. O `node_check.sh` fica no fluxo normal da régua. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:33–34,566–571` · `bin/suite_impacto.py:110–111,192–198` · `bin/suite_impacto_contexto.py:29–34,61–63` · `bin/suite.sh:339–343` · `bin/regua.sh:20–23,155–159` |
| Selo de host que lê por caminho | Um diff em `bin/` força inteira. Se mudar só a entrada lida pelo selo, a proteção vem da execução separada dos `test_*.sh`. Por exemplo, há selo que abre `app/docs/BACKLOG.md`, caminho excluído pelo seletor. Sem `bin/tests` na candidata, a volta roda os selos da árvore da porta. Com a pasta vazia, passa com zero selos. `bin/suite_impacto.py:98–99,163–168` · `bin/tests/test_hook_estado_e_a_coluna.sh:23–31,79–83` · `bin/suite.sh:339–343` · `bin/regua.sh:7–22` |

Conferi em memória com `reconciliador.py`: retirei só a ligação de `ponto.tests.test_furo_parcial_sem_cobranca`, mantendo as outras duas. O seletor omitiu o módulo e devolveu recorte tanto com ele declarado no universo quanto sem ele. O selo da c1 exige as três ligações na fixture que ele próprio monta. A ligação no mapa real e os cinco REDs e o GREEN de negócio seguem [nao verificado]. `app/chamados/reconciliador.py:883` · `bin/suite_impacto.py:176–198` · `bin/tests/test_suite_impacto.py:52–75` · `bin/suite_impacto_replay.py:12–21,50–72`

### (b) SEM ACHADO — pouso canônico e certificação [nao verificado]

O `--motivo "pouso <OBRA>"` sem recorte continua na VM, pela trava, com as LABELS da régua. O certificador continua exigindo camadas, SHA, recibo do mesmo job/SHA, `rc=0`, `oom=0`, cada LABEL exatamente uma vez no `AMBIENTE argv` e `Ran = Found − podados`. `bin/suite.sh:528–533,585–595` · `bin/pista_certifica.sh:41–92`

Um recorte pode ter recibo verde e `rc 0`. O recibo normal da rota confere o job e o veredito, enquanto o certificador confere também o argv real. Passar `--motivo "pouso …"` numa volta que decidiu recorte manda esse recorte à VM. Se o seletor devolver `INTEIRA`, a porta limpa `ONLY` e usa as LABELS completas, sob a guarda de motivo. A execução e a certificação reais na pista seguem [nao verificado]. `app/core/tests/test_ambiente_do_run.py:30–40,50–56` · `bin/suite.sh:213–221,311–319,480–532,594–595` · `bin/pista_certifica.sh:67–92`

### (c) BLOQUEIA — origem e universo do mapa

- Há um publicador canônico no diff, com troca atômica via `os.replace`. Ele recebe o destino e confia no `HASNER_SHA` fornecido pelo lançador após validar seu formato. Não vincula o SHA ao conteúdo do `cwd` nem arbitra duas publicações concorrentes para o mesmo destino. A trava e a chamada real pela noturna da pista3 seguem [nao verificado]. `bin/suite_impacto_mapa.py:2–5,23–31,85–109`
- O leitor valida digest, formato, igualdade das LABELS, idade entre zero e 24 horas e SHA ancestral do `HEAD`. Para o universo, usa os módulos declarados no próprio TSV que ainda existem e acrescenta os encontrados pelo diff e pelos selos. Assim, um mapa com digest correto, SHA ancestral e universo incompleto passa. A seleção também ocorre antes dos selos e da foto ou medição usada para executar. Se a candidata mudar nesse intervalo, a porta pode rodar a árvore nova com a seleção anterior. `bin/suite_impacto.py:40–92,144–176,200–216` · `bin/suite.sh:208–209,339–343,385–394,443–470,585–595`
- Pelo produtor, retorno não zero, `FAILED`, `Ran` diferente da descoberta pós-quarentena ou módulo descoberto sem contexto impedem publicação. `OK (skipped=…)` pode passar se as outras condições fecharem. Uma tentativa recusada preserva o mapa anterior, e o leitor não tem veredito, job ou recibo no formato para distinguir a origem de outro TSV válido. `bin/suite_impacto_runner.py:8–13` · `bin/suite_impacto_mapa.py:49–72,85–95` · `bin/suite_impacto.py:18–37` · `bin/tests/test_suite_impacto.py:175–189`

### (d) FILA — semântica preservada, falta prova da rota nova

A trava da VM, o `75` de fila, o `--only` por labels e a lista fechada depois de `--` mantêm a semântica. Na régua, `--only` continua sem carimbo. Na porta, inteira sem motivo válido sai `2`. `--so-decidir` sai `0` antes da guarda e serve de diagnóstico. O wrapper da volta continua convertendo `2` da suite em `1` e preservando `75` quando ruff e disjuntor passam. `bin/trava_teste.sh:35–42` · `bin/regua.sh:63–68,175–191` · `bin/suite.sh:225–255,279–319,585–595` · `bin/volta_intermediaria.sh:35–48` · `bin/tests/test_volta_intermediaria_rc.sh:19–28`

- `test_suite_sh.sh` passou nas checagens estáticas do comando da seção 3 e da porta. Os mutantes com temporários ficaram [nao verificado] nesta revisão. `CLAUDE.md:95–96` · `bin/tests/test_suite_sh.sh:22–89,92–139`
- `test_suite_motivo.sh` usa helper, régua e trava dublês. Confere recusa, argv e `75`. A régua dublê é só uma atribuição de `LABELS`, então retorna sucesso sem exercitar os selos. O verde completo ficou [nao verificado]. O selo novo prova recusa sem motivo e os dois motivos em `--seco`. O selo de rota existente prova a volta com recorte. Falta a prova da promoção real para pista3 com `pre-opus` e VM com `pouso`. `bin/tests/test_suite_motivo.sh:23–46,89–113` · `bin/tests/test_suite_impacto.py:130–151` · `bin/tests/test_suite_rota_pista.sh:215–226`
- `test_labels_fonte_unica.sh` passou na cópia. Ele verifica cobertura de apps e duplicação literal, e emitiu aviso de hook ausente. O hook instalado na casa segue [nao verificado]. `bin/tests/test_labels_fonte_unica.sh:20–46,66–100`

### (e) BLOQUEIA — fallback dos selos e tempo total

**Zero `except` novos** nos arquivos novos e **zero líquidos** nos tocados. O único `except` do diff foi movido para `arvore_ast` com os mesmos três tipos. No caminho novo, falha de parse da fonte força inteira. `bin/vizinhos_da_volta.py:68–79,100–103` · `bin/suite_impacto.py:183–191` · `bin/suite_impacto_contexto.py:45–51`

Há teto de 30 s por Git do seletor, 10 s por `cat`, 7.200 s para o subprocesso da noturna e 300 s por selo, com as tolerâncias de término onde configuradas. Falta teto global para decisão e bateria. A espera e a coleta remotas já usam keepalive e até três tentativas, sem prazo total de parede. O fallback bloqueante pela LEI-AKITA 1 é aceitar os selos da árvore da porta quando falta a pasta na candidata, ou aceitar zero selos quando ela vem vazia. A conversão de mapa imprestável em inteira é explícita e exige o motivo vigente para executar. `CLAUDE.md:17–19` · `bin/suite_impacto.py:72–74,144–157,178–208` · `bin/suite_impacto_mapa.py:49–52` · `bin/regua.sh:7–22` · `bin/suite.sh:311–319,339–343,484–509`

### (f) FILA — escritores e leitores

| Artefato | Quem escreve e quem lê |
|---|---|
| `mapa.tsv` | `suite_impacto_mapa.py` serializa, valida e publica. `suite.sh` resolve o caminho, `vizinhos_da_volta.py` encaminha e `suite_impacto.py` lê e decide. O produtor também lê os bytes em memória para validar antes da publicação. `bin/suite_impacto_mapa.py:85–95` · `bin/suite.sh:205–209` · `bin/vizinhos_da_volta.py:100–103` · `bin/suite_impacto.py:144–168` |
| `.porque` | `volta_intermediaria.sh` escolhe `$OUT.porque`. O seletor emite os motivos em stderr e `suite.sh` redireciona, relê e pode acrescentar `INTEIRA`. A volta lê com `awk` para contar labels. Se a porta recusar antes do redirecionamento, por exemplo com `--motivo ''`, o contador pode ler o `.porque` de uma volta anterior com o mesmo `OUT`. `bin/volta_intermediaria.sh:13–19,35–42` · `bin/suite.sh:169–182,205–212,298–301` · `bin/suite_impacto.py:138–141,211–216` |
| LABELS | A declaração está em `regua.sh`. Leitores do fluxo são `suite.sh`, o produtor noturno e `pista_certifica.sh`. O seletor compara a lista recebida com o conjunto no TSV. Também leem a régua o pre-push e o selo de fonte única. `bin/regua.sh:40,178` · `bin/suite.sh:198–209` · `bin/suite_impacto_mapa.py:23–29` · `bin/suite_impacto.py:148–150` · `bin/pista_certifica.sh:67–87` · `bin/pre-push.sh:184–185` · `bin/tests/test_labels_fonte_unica.sh:20` |

### (g) SEM ACHADO no diff anexo — JUIZ-FECHADA

Apliquei a regra do juiz aos 11 caminhos do **diff.patch** e ao texto dos dois selos novos. Nenhum dos 12 arquivos fechados aparece entre os caminhos e nenhum dos dois selos nomeia um deles. O `r.md` cita `bin/pre-push.sh` em **outro intervalo**, `2d91d5905..7cd053ac`. Esse intervalo e o hash da cópia ficaram [nao verificado]. Se esse `pre-push.sh` integrar o diff de pouso, entra na lista fechada. `bin/codex_pergunta.sh:276–285,330–340` · `bin/tests/test_suite_impacto.py:1–193` · `bin/tests/test_suite_impacto.sh:1–4` · `CLAUDE.md:389–393`

## 29/11 18:16 · sessao c7d94c823bb5 · RAZAO-DA-SOBRA · construtor · origem=Code

**RAZAO-DA-SOBRA c11 entregue na cópia sobre `14eefdd9764d8a9c15e2f18fb8a04e6b96dbac39`.** Tela e PDF usam as ocorrências da mesma linha do espelho. Com ata, a razão vem da foto. Sem ata, a grade fornece a ocorrência visual e ambos exibem **Desconhecida**. O PDF consulta a grade viva apenas no ramo de créditos do Art. 62. `app/ponto/services/espelho.py:709` · `app/escala/services/leitor_celula.py:210` · `app/relatorios/pdf_espelho.py:536` · `app/relatorios/pdf_espelho.py:543` · `app/relatorios/pdf_espelho.py:556`

### RED → mutante

| Bloqueio | RED na c10 | Mutante ensaiado em memória |
|---|---|---|
| **(a) Fonte da razão** | Sem ata, o PDF trouxe `BATIDA_REPETIDA` e a tela trouxe `[]`. Na cura, ambos recebem `DESCONHECIDA`. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:108` | Restaurar a escolha paralela da c10 só no PDF recoloca `BATIDA_REPETIDA` no PDF. Remover a abstenção na projeção da grade recoloca a razão viva nos dois. O RED falhou nos dois ensaios. `app/relatorios/pdf_espelho.py:556` · `app/escala/services/leitor_celula.py:210` |
| **(f) Ata mista** | A c10 marcou só o PK 31 às 21:15. A cura também marca a sobra legada quando há uma única candidata, às 21:16 ou no mesmo minuto depois de reservar o PK. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:116` | Retornar só as ocorrências identificadas sempre que houver algum PK descarta a sobra legada e derruba os dois subcasos. `app/escala/services/leitor_celula.py:221` |
| **(f) CxR sem medida** | `None` saiu como `PERIODO_ADICIONAL` na fonte e na leitura da foto. Agora sai `DESCONHECIDA`. Os casos medidos `False` e `True` conservam seus respectivos códigos. A compatibilidade da foto antiga ocorre em memória. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:127` | Restaurar a decisão booleana na fonte ou retirar a correção da foto antiga derruba a asserção correspondente. `app/escala/orfa_classe.py:119` · `app/escala/services/leitor_celula.py:195` |
| **(e) Selo do coletor** | Com uma sobra legada e duas candidatas no minuto, a c10 marcou `[31, 32]` e zerou os abertos. Na cura, a sobra aparece como **batida não identificada**, com as duas candidatas preservadas. Com PK lavrado, a cura marca só `[31]` e conserva um aberto. Esse último caso com ata já tinha a contagem correta na c10. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:163` · `app/relatorios/pdf_espelho.py:860` | Manter a chamada à porta e trocar a seleção por PK por `HH:MM → DESCONHECIDA` passa na catraca AST. No caso com PK, o mutante entrega `marcadas=[31, 32]`, `turnos_abertos=0`, `entradas_turno_aberto=set()` e `datas_turno_aberto=[]`. O selo comportamental falha. `app/ponto/tests/test_razao_sobra_porta_pdf.py:182` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:173` · `app/relatorios/pdf_espelho.py:556` |

Resultado local sem banco: **4 REDs na c10, 7 falhas de asserção e 0 erros. Na cura, 10 testes passaram**, incluindo os seis selos anteriores. Os seis mutantes acima falharam por asserção. A certificação do rito e da suíte fica com o Code e o opus verificador. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:108` · `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:25` · `app/ponto/tests/test_razao_sobra_porta_pdf.py:175`

### Quem escreve e quem lê

| Campo | Escrita e leitura |
|---|---|
| `ata.orfas`, `ata.n_orfas`, `ata.razoes_orfas` | `ata_do_dia` monta a foto. `lavrar_veredito` atribui e `carimbar` persiste. `sobras_da_ata` projeta **uma ocorrência por sobra** e conserva a multiplicidade legada. A grade da célula, o espelho, o supra, o cartão da célula e o placar leem essa porta. `app/ponto/services/cartorio.py:769` · `app/ponto/services/cartorio.py:798` · `app/ponto/portas/celula.py:1128` · `app/ponto/portas/celula.py:1238` · `app/escala/services/leitor_celula.py:186` · `app/escala/services/leitor_celula.py:470` · `app/ponto/services/espelho.py:715` · `app/ponto/supra_juiz.py:536` · `app/relatorios/cartao_pela_celula.py:294` · `app/ponto/services/cartorio.py:810` |
| `batida_id`, `instante`, `data`, `tipo`, `hora`, `razao`, `escala_nao_descreve` | `razao_da_sobra` produz os campos e a grade publica a lista. A porta de leitura usa PK para identidade, hora para a ocorrência legada e `escala_nao_descreve` para corrigir a leitura da foto antiga. `hora_da_sobra` usa `instante` como reserva de apresentação. O placar lê também PK e instante. `data` e `tipo` da ocorrência são transportados pela projeção. Leitura direta desses dois campos pelos consumidores alterados **[nao verificado]**. `app/escala/orfa_classe.py:129` · `app/escala/utils.py:1036` · `app/escala/services/leitor_celula.py:180` · `app/escala/services/leitor_celula.py:195` · `app/escala/services/leitor_celula.py:216` · `app/ponto/services/cartorio.py:811` |
| `orfas_grade`, `sobras_sem_batida`, `Batida.orfa`, `Batida.razao_orfa` | `montar_dias` publica `orfas_grade`. A tela e o coletor PDF leem a lista. A porta de projeção cruza as ocorrências com o PK das batidas exibidas e só recorre ao minuto para uma ocorrência legada com uma candidata restante. O coletor preenche em memória os campos de renderização e usa os instantes das sobras vinculadas na contagem de abertos. Tela, PDF e supra usam o mesmo vocabulário da razão. `app/ponto/services/espelho.py:871` · `app/templates/ponto/espelho.html:249` · `app/escala/services/leitor_celula.py:221` · `app/relatorios/pdf_espelho.py:556` · `app/relatorios/pdf_espelho.py:565` · `app/relatorios/pdf_espelho.py:854` · `app/core/templatetags/hasner_filters.py:22` · `app/ponto/supra_juiz.py:539` · `app/escala/orfa_classe.py:68` |
| Folha, TXT e chamados | `grade_do_fechamento` e a declaração de chamados leem `grade_da_celula`. A causa de folha lê a presença de `orfas`; a retenção consulta a célula. As rubricas do TXT e os totais do cartão vêm dos eventos do fechamento. `ExportacaoDominio.registrar` grava o conteúdo do TXT. `app/folha/export.py:329` · `app/chamados/services/declaracao_texto.py:104` · `app/folha/causas.py:43` · `app/folha/export.py:1438` · `app/folha/export.py:836` · `app/relatorios/cartao_pela_celula.py:92` · `app/folha/models.py:174` |

### Arquivos tocados

`app/core/templatetags/hasner_filters.py:22`, `app/escala/orfa_classe.py:68`, `app/escala/services/leitor_celula.py:186`, `app/ponto/services/espelho.py:502`, `app/ponto/supra_juiz.py:535`, `app/relatorios/pdf_espelho.py:556` e `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:1`. Os sete arquivos compilaram em memória. O diff tem **0 `except` adicionados e 0 removidos**. A compatibilidade da foto antiga é de leitura e o teste confere que a ata fica intacta. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:156`

### Fila e pista

- **FILA (a)** — guarda de versão no ramo `nunca_bateu`. Uma sobra apurável chegando por esse ramo **[nao verificado]**. `app/ponto/services/cartorio.py:1276` · `app/ponto/services/cartorio.py:1330`
- **FILA (d)** — cálculo em leitura e caminhos de relavra da 09, inclusive `forcar` e `precedencia`. Impacto no PDF da 09, hashes e equivalência em produção **[nao verificado]**. `app/ponto/services/cartorio.py:1501` · `app/ponto/services/cartorio.py:2181` · `app/ponto/portas/celula.py:1242`
- **FILA (e)** — relógio ambiente no `folha_manda` chamado pelo espelho e no cartório unitário. `app/ponto/services/espelho.py:1337` · `app/ponto/services/cartorio.py:2140` · `app/ponto/services/cartorio.py:2161`
- **FILA (f)** — diferença de insumo na parcial noturna entre deslocamento desde a meia-noite da linha e `HH:MM`. Ocorrência em produção **[nao verificado]**. `app/escala/orfa_classe.py:77` · `app/escala/utils.py:1336`
- **Pista, [nao verificado]** — fonte com ORM, lavra e col306, leitores com PDF real e equivalência de dinheiro, causa e retenção, espúria no cartão, borda da folha e tetos SQL. `app/escala/tests/test_razao_sobra_fonte.py:86` · `app/ponto/tests/test_razao_sobra_lavra.py:25` · `app/ponto/tests/test_razao_sobra_lavra.py:193` · `app/ponto/tests/test_razao_sobra_leitores.py:134` · `app/ponto/tests/test_razao_sobra_leitores.py:231` · `app/relatorios/tests/test_cartao_marca_espuria.py:70` · `app/folha/tests/test_borda_celula.py:11` · `app/relatorios/tests/test_selo_job_lote_espelho.py:50` · `app/ponto/tests/test_selo_chokepoint_escrita.py:491`

## 29/11 18:16 · sessao 7844bddda63a · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

## (a) SEM ACHADO — delta c12 → c13

A c13 alterou um único arquivo, no helper dos dois RED_4. Acrescentou a pergunta `intervalo_volta` ao caso acusador e duas asserções: o plano de fechamento deve apontar essa pergunta como impedimento, e a pergunta de saída deve continuar com a data de 17/09 e a FK da célula de 01/11. Nenhuma asserção anterior foi suprimida ou teve o esperado trocado. As igualdades de `cods[DIA] == [CSF]` e das fotos do chamado, da pergunta e das decisões mudaram de posição, ficando depois das verificações de `julgada_em` e `impressao`. `5f1260bfa:app/ponto/tests/test_csf_turno_sem_marcos.py:272–307`, `685dad4f7:app/ponto/tests/test_csf_turno_sem_marcos.py:272–313`.

## (b) BLOQUEIA — o fecho ordinário contorna o veto no mesmo ato

O caminho é alcançável pelo código de produção com a regra da obra. A pista da c12 chegou ao contador de proteção `1` com `carimbar.assert_not_called()` satisfeito e depois encontrou `cods[DIA] == []`. A ocorrência em produção, a quantidade de casos e o efeito observado na madrugada seguinte são [nao verificado]. `red4_falha.txt:9–12`, `5f1260bfa:app/ponto/tests/test_csf_turno_sem_marcos.py:292–294`, `app/config/crons.py:616`, `app/ponto/management/commands/processar_cartorio.py:59–65`.

1. **Primeira passada.** O cartório usa a ata corrente para provar a saída e confirma que a premissa do turno morreu. A guarda encontra a pergunta factual datada de setembro pela FK, F6 relê a data gravada, e K6 reconhece a 09 entregue. O ramo soma `1`, conserva o protesto e deixa `sem_protesto_fim` vazio. O chamado segue fora dos adiados pela lâmpada. `app/ponto/services/cartorio.py:973–990,1525–1530,1554–1583,1640–1644`, `app/chamados/services/fio.py:1470–1480,1513–1523`, `app/chamados/services/vigia_fio.py:849–855`.
2. **Fecho ordinário.** Com `COBRANCA_SEM_FURO` ainda presente, o B5.3b chama `reconciliar`. A guarda da premissa lê a ata em curso e aceita o dia completo. A guarda da pergunta viva pula a pergunta entregue pelo `data_evento` **antes** de chamar C6. Sem outra viva que segure o chamado, `_gravar_estado` repete a mesma leitura, grava `resolvido` e o cartório enfileira a célula em `rejulgar`. Esse fecho ordinário já existia no main. `app/ponto/services/cartorio.py:1684–1697`, `app/chamados/models.py:233–257,379–404,436–440,670–674,691–711,804–805,1345–1367`, `app/chamados/juizes.py:554–567`, `bafb36d5b:app/ponto/services/cartorio.py:1626`.
3. **Segunda passada no mesmo ato.** O despacho usa `forcar=True`, sem passar `compor_csf`, cujo default é `False`. O corpo relê os chamados e o resolvido sai de `vivos`. No caso da pista, o classificador fica sem protesto e escreve `[]` por cima de `[CSF]`. A lavra ordinária deriva `concorde` e persiste `protestos=[]`. A retenção viva `espelho_cobranca_indevida` daquele dia de novembro cai, pois a folha a deriva do veredito e dos protestos gravados. `app/ponto/services/cartorio.py:1087–1091,1200–1201,1396,1474,1557–1585,1972–1999`, `app/ponto/supra_juiz.py:476–484`, `app/escala/models.py:1624,1635–1642`, `app/ponto/portas/celula.py:1127–1135,1231–1238`, `app/folha/export.py:1409–1433`.
4. **Carimbo da pergunta.** No caso da pista, o carimbo de materialização ainda estava ausente no ponto da falha. O S143 síncrono filtra disputas abertas e roda dentro da sua cerca. O fecho pode, separadamente, relavrar a projeção S2 da pergunta. Depois, a ata ou o veredito gravado emite `EventoCelula`. O consumidor por minuto relê E2 para o colaborador inteiro. A célula `concorde` pode admitir a pergunta de setembro no seletor, inclusive sob disputa fechada. Se C6 a der por morta, a pergunta passar pela checagem de tranca e a porta aceitar o carimbo, E2 grava `celula_absolveu`. Nesse caminho o coletor está desligado e a guarda de escrita só age dentro de um ato cercado. O carimbo pode, portanto, cair já no consumo seguinte. Preservação efetiva da pergunta, do TXT e do retrato de setembro nesse caso [nao verificado]. `app/chamados/models.py:308–325,3420–3424,3497–3523,3863–3867`, `app/chamados/signals.py:91–119`, `app/chamados/services/disputa_emissao.py:2005–2018,2044–2048`, `app/ponto/portas/celula.py:977–1002`, `app/config/crons.py:394`, `app/chamados/reconciliador.py:651–653,679–699,747–762,783–794,1513–1515`, `app/chamados/services/fio.py:1544–1551,1635–1642`.

A madrugada seguinte pode pular a célula se a impressão final já estiver em dia. O cron roda sem `--forcar`, e o diff deixou `REGRA_VERSOES` intacta. A perda de `cods` e da retenção do dia, quando o fecho acontece, já se dá na segunda passada do primeiro ato. `app/config/crons.py:616`, `app/ponto/services/cartorio.py:165,1488–1505,1583,1975–1999`, `app/folha/export.py:1409–1433`.

A pergunta de novembro é uma condição acrescentada à fixture. É um motivo que o chamado de turno pode atender, mas sua presença no caso real é [nao verificado]. No teste ela faz o plano devolver `([pergunta_aberta], None)`, impedindo justamente o fecho que fez a c12 falhar. `app/chamados/models.py:393–414,436–448,4174–4186`, `app/ponto/tests/test_csf_turno_sem_marcos.py:272–285`.

## (c) SEM ACHADO nas curas 1, 2 e 5 — universo e data seguiram o desenho da c12

| Cura | Triagem |
|---|---|
| **1 — SEM ACHADO** | O veto impede a composição e a lavra ordinária segue. Saíram `csf_protegidos`, o descarte da ata e o `continue` desse ramo. O avulso volta a aplicar precedência. Isso preserva o raio solicitado e permite o fecho descrito em (b). `718558cc5:app/ponto/services/cartorio.py:1581–1584,2205`, `app/ponto/services/cartorio.py:1572–1583,1972–1999,2198–2200`. |
| **2 — SEM ACHADO** | Usa `veto_de_competencia` sobre os dias de F6, mais a data da célula. `None` veta. Janela e K6 continuam nas autoridades existentes. `app/ponto/services/cartorio.py:1572–1576`, `app/chamados/services/fio.py:1470–1480,1513–1523`, `app/chamados/services/vigia_fio.py:845–855`. |
| **3 — FILA** | O universo literal pedido no laudo c9, `qs_perguntas_absolviveis(c).filter(celula_id=cel.pk)`, saiu na c12. A guarda lê **todas** as perguntas com a FK antes da lavra, inclusive as ainda excluídas pelo veredito acusador. E2 seleciona **depois**, por colaborador. O alcance residual fica na B2b. `5b3f450a0:app/ponto/services/cartorio.py:1570`, `app/ponto/services/cartorio.py:1572`, `app/chamados/reconciliador.py:679–699,747–762`, `app/chamados/services/fio.py:1544–1548`. |
| **4 — SEM ACHADO** | A questão do laudo virou critério executável na c12. `cel.data` entra primeiro em `dias_csf`, e o RED específico cobra o veto pela data da célula. O commit c12 atribui a decisão ao item 5 do aval `LEIS-DO-FIM-DA-TARDE-2911-1630`. O texto literal desse item [nao verificado]. `app/ponto/services/cartorio.py:1573–1576`, `app/ponto/tests/test_adesao_cartorio_memoria.py:232–233,428–447`. |
| **5 — SEM ACHADO** | `Policy Enforcement Point` é o rótulo usado nos commits c10 e c12 e descreve o ramo que aplica o veto existente. O `Single Writer Principle` apontado no laudo está na mensagem histórica da c9. A c13 marca `n/a (instrumento)` para o delta da fixture. `app/docs/GLOSSARIO.md:12,33`, `app/ponto/services/cartorio.py:1572–1580`, `app/ponto/tests/test_csf_turno_sem_marcos.py:272–307`. |

## (d) BLOQUEIA — mutante ORM sem execução e caminho original sem cobertura na c13

Rodei os **14 testes de memória**, todos verdes. Reintroduzi `csf_protegidos` e os pulos da c9 apenas em memória, mantendo o veto da c13. O RED avulso caiu com **1 falha de asserção e 0 erros**, em `julgada_em`, com a mensagem “o veto da composição permite a lavra do fato novo”. O RED_4 ORM parou no import de `django.contrib`. A falha esperada com o mutante é a asserção de `julgada_em`, agora antes de `cods[DIA]`. Verde ORM, primeira falha do mutante ORM e suíte integral da c13 [nao verificado]. `718558cc5:app/ponto/services/cartorio.py:1046,1202,1289,1450,1581–1584,2205`, `app/ponto/tests/test_adesao_cartorio_memoria.py:213–214,426–435`, `app/ponto/tests/test_csf_turno_sem_marcos.py:5,299–305`.

O RED_4 tem condições positivas para o recorte que executa. Exige proteção `1`, nova lavra e IDs novos de outbox, além de verificar que o consumidor chamou E2. A lacuna é o caso com **só** a pergunta entregue. A fixture c13 impede sua segunda passada, e o teste de memória substitui tanto o fecho ordinário quanto E2. A checagem do consumidor confirma entrada em E2, sem conferir `processado_em` nem a retenção após o consumo. `app/ponto/tests/test_csf_turno_sem_marcos.py:272–285,299–331`, `app/ponto/tests/test_adesao_cartorio_memoria.py:293–304,376–389`, `app/chamados/reconciliador.py:1547–1556`.

## (e) BLOQUEIA — relógio no novo caminho de prova

- **SEM ACHADO — `except`.** Contei **0** cláusulas `except` adicionadas em c12 → c13 e **0** em main → c13. O `except` da precedência é preexistente. `app/ponto/tests/test_csf_turno_sem_marcos.py:272–307`, `bafb36d5b:app/ponto/services/cartorio.py:2125–2132`, `app/ponto/services/cartorio.py:2198–2205`.
- **BLOQUEIA — relógio.** A chamada nova `pergunta_viva(pergunta)` no candidato CSF omite `hoje` e `agora`, embora o ato já os receba. No degrau temporal, C6 pode cair em `timezone.localdate()` e chamar `classificar_falta` com `agora=None`. A lavra da célula recebe o instante da borda. A relavra S2 do chamado também lê o relógio internamente, em caminho preexistente. `app/ponto/services/cartorio.py:978–989,1044–1057,1975–1998`, `app/chamados/juizes.py:633–646,914–946,1571–1578`, `app/chamados/veredito_lavrado.py:270–275`, `CLAUDE.md:436–442`.
- **SEM ACHADO — segundo juiz ou escritor novo.** A composição chama os juízes de marco, premissa, C6 e K6 e usa o mesmo `classificar_dia` nas duas classificações. As escritas continuam nas portas de estado, da célula e do carimbo. **FILA** para a consulta de adesão em lote já existente, que ainda repete o filtro `retratada_em__isnull=True`. A leitura mexida nesta obra delega a `batidas_apuraveis`. `app/ponto/services/cartorio.py:965–989,1431–1440,1557–1580,1975–1999`, `app/chamados/models.py:670–674,3420–3426`, `app/ponto/services/adesao.py:30–36,48–65`, `app/ponto/turnos.py:2960–2968`.
- **SEM ACHADO — significado novo de campo.** `data_evento` já guarda dia do turno em pergunta factual e dia civil em conversa. F6 respeita `conversa` nas duas leituras. `csf_competencia_protegida` conta vetos na classificação inicial, enquanto `cods[data]` guarda a classificação da última passada. Um contador `1` com `cods[data] == []` é possível no mesmo ato. `app/chamados/juizes.py:339–343`, `app/chamados/services/fio.py:1513–1523`, `app/ponto/services/cartorio.py:1036–1042,1574–1583`.

## (f) SEM ACHADO de escritor novo — mapa de escrita e leitura

| Campo ou valor | Quem escreve → quem lê |
|---|---|
| **Batida** — `pk`, `colaborador_id`, `timestamp`, `tipo`, `retratada_em` | `registrar_batida` insere, `retratar_batida` e `restaurar_batida` mudam a retratação. `batidas_apuraveis` filtra e ordena para adesão e grade. O cartório lê a primeira marca e põe PK, tipo e instante na impressão. `app/ponto/registro_batida.py:170–178,287–318`, `app/ponto/turnos.py:2960–2968`, `app/ponto/services/adesao.py:30–36`, `app/ponto/services/cartorio.py:503–508,1246–1250,1278`. |
| **TurnoMaterializado** — colaborador, dia, entrada, saída | `recompute_turnos` monta e insere. O reconciliador lê turnos com entrada e sem saída e recorta pela data ou pelo `entrada_timestamp` do chamado. `app/ponto/nucleo.py:40–59`, `app/chamados/reconciliador.py:96–115,140–158,287–290`. |
| **Célula** — `pk`, `colaborador_id`, `data`, `trabalha`, `dna`, `escala_geradora_id` | A geração cria a linha, a regeneração e a edição alteram a previsão pela porta. O cartório lê data, DNA e `trabalha` para janela, impressão, classificação e seleção por FK. O carregador de cadastro lê o vínculo do dia. `app/ponto/portas/celula.py:289–310,646–659`, `app/ponto/services/cartorio.py:1016–1022,1213–1219,1434–1448,1561–1574,2162–2174`, `app/escala/alimentacao.py:228`. |
| **Cadastro, cobertura e grade** — `isento_ponto`, `data_demissao`, vínculo, `cob.status`, marcos e batidas do dia | A porta de cadastro recebe os campos do colaborador, o Passe Livre grava a isenção, a porta de ausência mantém a cobertura e a grade produz os marcos. O cartório lê esses insumos e entrega a `classificar_dia`. `app/colaboradores/services/colaborador.py:126`, `app/colaboradores/views.py:179–182`, `app/ponto/services/ausencia.py:262`, `app/ponto/turnos.py:2575`, `app/escala/utils.py:2138`, `app/ponto/services/cartorio.py:1213–1228,1250–1254,1264–1265,1434–1446,1514–1519`. |
| **Lavra da célula** — `ata`, `veredito`, `veredito_via`, `veredito_em`, `protestos`, `status_dia`, `julgada_em`, `impressao`, `ausencia_id`, `tem_entrada`, `tem_saida`, `insumos_em` | `lavrar_veredito`, `carimbar` e `carimbar_precedencia` gravam. O cartório lê carimbo e impressão para decidir o pulo. C6, a premissa e E2 leem ata ou veredito. O leitor de status lê a coluna lavrada e a folha lê veredito e protestos. `app/ponto/portas/celula.py:1061,1127–1138,1226–1253`, `app/ponto/services/cartorio.py:1488–1505`, `app/ponto/status_dia.py:201`, `app/chamados/juizes.py:460–474,1547–1570`, `app/chamados/models.py:1345–1367`, `app/chamados/reconciliador.py:747–762`, `app/folha/export.py:1409–1433`. |
| **Chamado** — `pk`, `colaborador_id`, `celula_id`, `modulo_origem`, `subcategoria`, `contexto_json`, `status_local`, `resolvido_em`, `via_encerramento` | `abrir` e `criar` nascem pela porta. O emissor fornece `data_turno` e `entrada_timestamp` e espelha os marcos. A rejunção pode ligar a célula. `_gravar_estado` persiste a transição. Cartório, catálogo, juiz do dia, guarda do chamado, S143 e fila leem esses campos. `app/chamados/models.py:899,1120–1165,240–257,304–308`, `app/ponto/management/commands/processar_alertas_avancados.py:121–129`, `app/ponto/management/commands/detectar_ausencias.py:544`, `app/chamados/rejuncao.py:38`, `app/ponto/services/cartorio.py:132–161,965–985,1474–1479`, `app/chamados/catalogo/modulos.py:219–225`, `app/chamados/models.py:361–387,691–711`, `app/chamados/signals.py:91–117`, `app/chamados/services/painel.py:158`. |
| **Pergunta e disputa** — `pk`, `disputa_id`, `chamado_destino_id`, `celula_id`, `motivo`, `instancia_marco`, `conversa`, `data_evento`, `fechada_em` | `_nascer` insere a pergunta, `gravar_dia_do_fato` atribui a data, `reapontar_resolvedora` pode mudar o destino e `rechavear_data_evento` pode mudar a FK. `DisputaSupervisao.fechar` grava o fecho. O candidato lê a âncora, a FK, o motivo e `conversa`. A guarda local lê a data pela âncora, F6 lê pela FK e PK, e S143 lê o fecho da disputa. `app/chamados/models.py:3318–3328,2191–2193,349–387`, `app/chamados/services/fio.py:950–974,1194–1203,1513–1523`, `app/ponto/services/cartorio.py:982–989,1572–1574`, `app/chamados/services/disputa_emissao.py:2044–2048`. |
| **Resposta, validação, carimbo e projeção S2** | A resposta entra pela porta de emissão de disputa, a validação pela porta de validação e o carimbo por `PerguntaDisputa.carimbar`, que atribui `materializada_em`, `materializada_por_id` e `via_resolucao`. `DecisaoPergunta.registrar` persiste a projeção e os atos aplicáveis. S2 grava `veredito_lavrado`, `julgado_em` e `janela_expira_em`. C6 lê a decisão composta, E2 filtra carimbo e validação, e a tarefa do dia lê a lavra S2 vigente. `app/chamados/services/disputa_emissao.py:1532–1533,1762–1768`, `app/chamados/services/validacao.py:164–179`, `app/chamados/models.py:3420–3424,3487–3493,3511–3523`, `app/chamados/veredito_lavrado.py:254–275`, `app/chamados/juizes.py:1502–1524`, `app/chamados/reconciliador.py:747–762`, `app/chamados/services/tarefa_do_dia.py:441–444`. |
| **Competência, TXT e retrato** — empresa, corte, mês, ano, vigência, `invalidada_em`, conteúdo, hash, linhas e `lavrado_em` | O cadastro grava o corte e `janela_atual` o lê. `ExportacaoDominio.registrar` e `invalidar` gravam o TXT e sua invalidação, K6 lê a vigência. `lavrar_retrato_folha` grava as linhas e o instante, `linhas_do_retrato` lê a foto. O RED compara as fotos da 09. `app/colaboradores/views.py:547–563`, `app/ponto/janelas.py:42–63`, `app/folha/models.py:158–162,174–187`, `app/folha/export.py:685–699`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`, `app/folha/retrato_folha.py:134–146`, `app/ponto/tests/test_csf_turno_sem_marcos.py:326–331`. |
| **Trava, anotação, filas e contadores** | `trava_na_ordem` registra o colaborador e `julgar_celula` consulta o registro para produzir `_tem_chamado_vivo_de_batida`, lido por `julgar_colab`. O corpo produz `dias_csf`, `cods`, `rejulgar`, `_adiados_pela_lampada` e os contadores. O veto lê os dias, a janela preenche o memo, o orquestrador drena as filas, a fábrica lê as datas julgadas e o comando imprime os contadores. `app/chamados/models.py:2972`, `app/chamados/services/trava_do_colaborador.py:39–46,58–68`, `app/ponto/services/cartorio.py:1016–1022,1061–1117,1442,1574–1583,1640–1644,1692–1697,1997–1999,2162–2168`, `app/chamados/services/vigia_fio.py:849–855`, `app/ponto/management/commands/processar_cartorio.py:66–72`. |
| **Outbox, trilha e retenção** | A porta da célula emite `EventoCelula` com FK, colaborador e data. O consumidor lê pendentes, grava `processado_em` ou `tentativas` e `erro`, e devolve `eventos` e `falhas`. A transição e a lavra registram a trilha que o RED lê. A folha deriva a retenção da célula e `o_que_segura` publica o motivo para o dia. `app/ponto/portas/celula.py:981–1002,1136–1141`, `app/chamados/models.py:304–308,416–427`, `app/chamados/reconciliador.py:1389–1392,1493–1499,1547–1558`, `app/folha/export.py:1395–1433`, `app/folha/fora_da_folha.py:298–319`, `app/ponto/tests/test_csf_turno_sem_marcos.py:115–118,315–324`. |

## 29/11 18:16 · sessao 5110e3cd367c · FERIADO-L097-MOTOR · construtor · origem=Code

**C16.** O único arquivo tocado foi `test_feriado_um_juiz_porta.py`, com **0 `except` novos**. O caso `DiaPago` exige `RuntimeError` por fora e confere em `exception.__cause__` o tipo `RuntimeError` e a mensagem exata `falha de lavra`. O caso do retrato continua conferindo a exceção direta. As asserções de vigência, pagamento zero, carimbos, retrato e nova tentativa foram preservadas. [Teste C6](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_um_juiz_porta.py:938) [nao verificado]

**Origem e leitores da exceção.** `recalcular_fechamento_mes` guarda a falha de `DiaPago`, relança e a encadeia com `raise RuntimeError(...) from _e_colab`. O `git blame` da `main` local atribui o embrulho a `8639de6ca7`, ancestral da `main` e da c15. A obra passou a usar esse contrato de `propagar_falha=True` no recálculo síncrono da revogação. O C6 lê a causa, e o teste da revisão de batida já confere a mensagem externa e a causa. [Captura](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/fechamento.py:1338) · [Embrulho](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/fechamento.py:1399) · [Chamada síncrona](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/fechamento.py:1954) · [Teste da revisão](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_um_juiz.py:215)

**Escritor e leitores da revogação.** `_marcar_revogada` grava o carimbo, o motivo e os minutos dentro do `atomic` da porta. `vigentes()` lê o carimbo. A porta consulta esse filtro antes de repetir o ato, e o motor, o retrato e a Gestão leem as decisões vigentes. O lote lê o retorno `['revogada']`. [Escrita](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:420) · [Atomic](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:439) · [Vigência](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/models.py:1282) · [Nova tentativa](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:501) · [Motor](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/motor_calculo_v2.py:1577) · [Retrato](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/he_pendente_lavrado.py:295) · [Gestão](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/gestao_he.py:92) · [Lote](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/he_pendente_lavrado.py:193)

**RED → mutante.** Em memória, com persistência e transações simuladas, a c15 reproduziu a falha de mensagem do anexo e os dois C6 passaram na c16. O mutante encerra o `atomic` logo após `_marcar_revogada` e roda o mesmo recálculo síncrono em seguida. A exceção ainda chega ao teste, mas a marca fica gravada. Os dois C6 falharam em `vigentes.exists()` com `a falha na lavra deixou a revogação gravada`. [Ponto do mutante](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:520) · [Asserção que derruba o mutante](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_um_juiz_porta.py:966) [nao verificado]

**[nao verificado]** C6 integrado no PostgreSQL, recorte `ponto folha` da c16 e incidência em produção. A certificação fica com o Code e o opus verificador.

## 29/11 18:12 · sessao a3d32994dc1c · SUITE-POR-IMPACTO · construtor · origem=Code

**SUITE-POR-IMPACTO c1.** A parte aberta está na cópia sobre `c8fe9d3646fe616989a08d9ebca8d37a38ea7b6e`, confirmado por `git rev-parse HEAD`. O selo local passou em **7 testes**, e **12 mutantes** falharam por asserção. O mapa real da pista3 e o PRONTO‑5(a) de negócio seguem **[nao verificado]**. `bin/tests/test_suite_impacto.py:70` · `app/docs/BACKLOG.md:1176`

### Entrega

- **Escreve o mapa:** `suite_impacto_mapa.py` é a entrada para a noturna da pista3. Recebe o `HASNER_SHA` do lançador, mede cobertura por módulo nos workers, confere a descoberta contra o veredito e publica atomicamente o TSV com SHA, instante, duração e universo. `bin/suite_impacto_mapa.py:39` · `bin/suite_impacto_mapa.py:57` · `bin/suite_impacto_mapa.py:93` · `bin/suite_impacto_contexto.py:61` · `bin/suite_impacto_runner.py:9`
- **Lê o mapa:** `suite.sh --volta` lê `logs/suite_impacto/mapa.tsv`, com caminho configurável por `SUITE_IMPACTO_MAPA`. O seletor compara a SHA do mapa com a árvore candidata, inclui testes novos ou alterados e justifica cada label. A régua fornece as labels e os selos de host. A volta registra os motivos em `.porque`. `bin/suite.sh:198` · `bin/suite.sh:208` · `bin/vizinhos_da_volta.py:99` · `bin/suite_impacto.py:77` · `bin/suite_impacto.py:176` · `bin/regua.sh:7` · `bin/regua.sh:40` · `bin/volta_intermediaria.sh:35`
- **Inteira:** mapa ausente, inválido, vencido, SHA incomparável e classes previstas devolvem `INTEIRA` com o motivo. Na porta real, `--so-decidir` devolveu `rc 0` e a tentativa sem motivo foi recusada com `rc 2`. A guarda aceita `pre-opus <OBRA>` ou `pouso <OBRA>`, com conferência de árvore e rota pela porta vigente. A classificação também força inteira quando muda a estrutura Python ou falta ligação para um arquivo tocado. `bin/suite_impacto.py:95` · `bin/suite_impacto.py:144` · `bin/suite_impacto.py:189` · `bin/suite.sh:142` · `bin/suite.sh:300` · `bin/suite.sh:528`

A conferência do diff encontrou **11 arquivos em `bin/` comum e zero `except` novos**. Entre `2d91d5905` e `7cd053ac`, `git diff --stat` mostrou 11 caminhos em `bin/`, com 4 inserções e 240 remoções. A lista foi `gerar_estado.py`, `pista_estado.py`, `pre-push.sh`, `regua.sh`, `suite.sh`, `trava_teste.sh` e, em `tests/`, `test_medida_suites_por_pouso.sh`, `test_porta_le_env_da_casa.sh`, `test_selo_espera_processo_morde.sh`, `test_suite_sh.sh` e `test_trava_teste.sh`. `app/docs/RELATO.md:5943` · `bin/codex_pergunta.sh:280`

### RED e GREEN locais

| Prova | Mutante que falhou por asserção |
|---|---|
| Três módulos do dossiê e contrato AST | Removi a ligação de `app/chamados/reconciliador.py` com `ponto.tests.test_furo_parcial_sem_cobranca`. O selo acusou essa label. Em outra cópia, suprimi a inclusão do contrato AST e o selo acusou a label estrutural. `bin/tests/test_suite_impacto.py:70` |
| Teste novo com função de produção alterada | Removi a entrada do teste novo pelo diff e, separadamente, a inclusão de arquivos locais não rastreados. `bin/tests/test_suite_impacto.py:79` · `bin/tests/test_suite_impacto.py:115` |
| Fall­backs | Suprimi separadamente a idade, a verificação de integridade, a regra para mapa ausente, a regra para SHA incomparável e a classificação dos caminhos. O selo exigiu o motivo de cada fallback. `bin/tests/test_suite_impacto.py:87` · `bin/tests/test_suite_impacto.py:97` |
| Guarda e publicação | Removi a guarda de motivo, a exigência de contexto de todos os módulos e a exigência de veredito verde, em três mutantes separados. `bin/tests/test_suite_impacto.py:130` · `bin/tests/test_suite_impacto.py:153` |

Na fixture, a seleção levou **4 de 5 módulos (80%)** e **5 de 6 (83,33%)** com o teste novo. Os selos `test_suite_sh.sh`, `test_labels_fonte_unica.sh`, `test_grep_q_sem_sigpipe.sh`, `test_fonte_unica_antes_do_uso.sh` e o contrato host `test_papel_prazo_nao_deriva.sh` passaram. Os 25 módulos da lista global passaram pela leitura sintática AST. A execução Django desses contratos e a bateria completa de host ficam **[nao verificado]**. `bin/tests/test_suite_impacto.py:70` · `bin/tests/test_suite_sh.sh:94` · `bin/tests/test_labels_fonte_unica.sh:31` · `bin/tests/test_grep_q_sem_sigpipe.sh:30` · `bin/tests/test_fonte_unica_antes_do_uso.sh:58` · `bin/tests/test_papel_prazo_nao_deriva.sh:54` · `bin/selos_globais_da_volta.txt:1`

### PRONTO‑5(a) e passagem ao Code

O replay emite um patch que retira a recusa no c2 e faz a guarda de nascimento devolver `None`. O patch passou em `git apply --check` sobre a base. O conferidor exige, caso a caso, quatro falhas de cobrança sob veto e uma falha de repetição com veto estável. **Os cinco REDs e o GREEN de negócio, a ligação dos três módulos no mapa real, o tempo e a idade reais do mapa e a chamada pela noturna da pista3 estão [nao verificado].** `bin/suite_impacto_replay.py:12` · `bin/suite_impacto_replay.py:26` · `bin/suite_impacto_replay.py:50` · `app/docs/RELATO.md:6917`

Para o selo fechado de rota, o rascunho é acrescentar um dublê que devolva `INTEIRA` e verificar três saídas: sem motivo, `rc 2` antes de SSH ou trava; com `pre-opus`, pista3; com `pouso`, VM. Em caso de corte do Ronald, a operação retorna a `--only` ou à inteira por motivo vigente. A certificação cabe ao Code e ao opus verificador. `bin/tests/test_suite_rota_pista.sh:215` · `bin/suite.sh:311` · `bin/suite.sh:528` · `CLAUDE.md:387`

## 29/11 18:11 · sessao 33badd369d0f · CUSTO-DE-COORDENACAO · verificador · origem=Code

**(a) FILA.** `_ruins(raiz)` cobre `.py`, `.html`, `.js` e `.md` em `app/`. A F4 acrescenta exatamente três dispensas. A base já pulava diretórios ocultos e os de `_FORA`, além de qualquer caminho terminado em `test_contract_vocabulario.py`. Na cópia, ficam fora, por exemplo, o `CLAUDE.md` da raiz, a migração inicial de Pautas e o CSS de produto. O filtro de extensão distingue caixa (`.PY`, `.HTML` e `.MD` ficam fora). `os.walk` não segue links para diretórios por padrão, e `open` segue links para arquivos. A sonda encontrou zero symlinks em `app/`. [test_contract_vocabulario.py:22](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:22) · [test_contract_vocabulario.py:39](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:39) · [CLAUDE.md:516](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/CLAUDE.md:516) · [0001_initial.py:8](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/migrations/0001_initial.py:8) · [hasner-ui.css:1](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/static/css/hasner-ui.css:1)

Continuam dentro `FABRICANTE.md` (registro de corridas), `RELATO-CHAMADO-EM-RAIA.md` (diário da raia) e `HANDOFF_SESSAO.md` (passagem em prosa). A sonda leu os três sem encontrar vocábulo vetado. Escrita automática recorrente de `FABRICANTE.md` **[nao verificado]**. [test_contract_vocabulario.py:45](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:45) · [FABRICANTE.md:1](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/docs/FABRICANTE.md:1) · [RELATO-CHAMADO-EM-RAIA.md:3](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/docs/RELATO-CHAMADO-EM-RAIA.md:3) · [HANDOFF_SESSAO.md:3](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/docs/HANDOFF_SESSAO.md:3)

**(b) SEM ACHADO.** A dispensa compara o caminho relativo inteiro, com caixa exata. `docs/RELATO.md` escapa. `x/RELATO.md` e `docs/relato.md` entram se a pasta for percorrida e o arquivo for legível. Confirmei os três casos em memória. [test_contract_vocabulario.py:29](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:29) · [test_contract_vocabulario.py:44](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:44)

**(c) BLOQUEIA.** Em memória, m1 morreu na asserção dos diários e m2 morreu nas duas asserções. O bloqueio é o P1 da árvore real: ele compara só os achados com `[]` e passou com zero arquivos na sonda. Os casos sintéticos provam que o detector encontra a palavra nas três extensões, mas não exigem nenhuma leitura em `RAIZ`. Na cópia, a sonda leu **3.713 arquivos** e retornou zero achados. O selo de host tem seu próprio caso de universo vazio, imprime `ZERO DECLARADO` e sai com o código de retorno da checagem de leitura, que pode ser `0`. Execução com `SimpleTestCase` e teste de metadados de `Pauta` **[nao verificado]**. [test_contract_vocabulario.py:61](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:61) · [test_contract_vocabulario.py:73](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:73) · [test_contract_vocabulario.py:87](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:87) · [test_relato_guarda_pedido_de_patch.sh:248](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/tests/test_relato_guarda_pedido_de_patch.sh:248) · [test_relato_guarda_pedido_de_patch.sh:285](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/tests/test_relato_guarda_pedido_de_patch.sh:285)

**(d) BLOQUEIA.** `except` **1 → 1**. O diff mostra o mesmo `except (UnicodeDecodeError, OSError): continue` na base (`test_contract_vocabulario.py:39` antes do patch) e em `_ruins` na c1. A falha silenciosa é herdada. Um `PermissionError` injetado fez a fonte sumir da varredura e `_ruins` devolver `[]`. Erro ao listar diretório também pode passar em silêncio, pois `os.walk` é chamado sem `onerror`. A sonda na cópia não registrou erro de leitura. [test_contract_vocabulario.py:39](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:39) · [test_contract_vocabulario.py:49](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:49) · [test_contract_vocabulario.py:63](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:63)

**(e) SEM ACHADO.** A dispensa dos três se sustenta pela função de registro. A autoria é mista no `RELATO`, o arquivo herda o conteúdo pela DIETA e o handoff tem gerador identificado. [CLAUDE.md:516](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/CLAUDE.md:516) · [RELATO-ARQUIVO.md:3](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/docs/RELATO-ARQUIVO.md:3) · [handoff_sessao.sh:346](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/handoff_sessao.sh:346)

| Diário | Quem escreve | Quem lê |
|---|---|---|
| `RELATO.md` | A sessão registra marcos. O vigia grava alarmes, o disjuntor registra recusas pela porta do vigia, `gerar_cortes.py` atualiza a tabela e `deploy_agendado.sh` registra eventos. [CLAUDE.md:516](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/CLAUDE.md:516) · [esteira_vigia.py:911](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/core/esteira_vigia.py:911) · [disjuntor.py:304](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/disjuntor.py:304) · [gerar_cortes.py:136](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/gerar_cortes.py:136) · [deploy_agendado.sh:44](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/deploy_agendado.sh:44) | O gerador do handoff, o Stop e o disjuntor leem para consultar o topo. `rc_sem_colher.py` lê marcas de colheita e `relato.sh` passa o arquivo ao raspador. [handoff_sessao.sh:106](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/handoff_sessao.sh:106) · [hook_stop_fila1.py:521](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/hook_stop_fila1.py:521) · [disjuntor.py:787](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/disjuntor.py:787) · [rc_sem_colher.py:102](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/rc_sem_colher.py:102) · [relato.sh:130](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/relato.sh:130) |
| `RELATO-ARQUIVO.md` | A sessão move os blocos do `RELATO` com mais de três dias pela DIETA. Escritor automático **[nao verificado]**. [CLAUDE.md:519](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/CLAUDE.md:519) · [RELATO-ARQUIVO.md:3](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/docs/RELATO-ARQUIVO.md:3) | A sessão registra uma consulta em `DOSSIES.md`, e o censo Esmeril registra ocorrências no arquivo. Leitor operacional recorrente **[nao verificado]**. [DOSSIES.md:158](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/docs/DOSSIES.md:158) · [esmeril_celula_censo_de_hoje.txt:30](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/esmeril_celula_censo_de_hoje.txt:30) |
| `HANDOFF-SESSAO.md` | `handoff_sessao.sh` gera a saída e grava o arquivo nos dois ramos do limite de linhas. [handoff_sessao.sh:346](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/handoff_sessao.sh:346) · [handoff_sessao.sh:350](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/handoff_sessao.sh:350) | Os hooks `SessionStart` de `compact` e `clear` leem o conteúdo. O Stop consulta o `mtime`. [settings.json:40](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/.claude/settings.json:40) · [settings.json:53](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/.claude/settings.json:53) · [hook_stop_fila1.py:1133](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/hook_stop_fila1.py:1133) |

## 29/11 18:11 · sessao 8d16342dcb28 · RAMO2-HERANCA-VAO · verificador · origem=Code

**BLOQUEIA o pouso da c6.** O diff do motor cabe no bloco liberado, mas muda a atribuição de jornada com vínculo único. Na virada, o PDF pode receber outra resposta, e os motores Comercial e Turno Partido podem devolver um dia diferente daquele usado no corte da fatia. [app/ponto/motor_calculo_v2.py:2595](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/motor_calculo_v2.py:2595) · [app/relatorios/pdf_espelho.py:419](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/relatorios/pdf_espelho.py:419)

**(a) SEM ACHADO — escopo físico do motor.** Conferi os blobs do patch anexo e reconstruí o anterior em memória. As **23 adições e 8 remoções** estão integralmente na preparação e no corpo do laço de herança de `MotorBase.calcular_mes`. As alterações ficam entre as linhas 2562 e 2611 da cópia. Nenhuma linha do motor fora do bloco. [app/ponto/motor_calculo_v2.py:2562](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/motor_calculo_v2.py:2562) · [app/ponto/motor_calculo_v2.py:2611](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/motor_calculo_v2.py:2611)

**(b) BLOQUEIA — o juízo local muda fora da virada em relação ao main anexo.** Mesmo com `_juizos=None`, `_novo_turno` já pode ser verdadeiro se o juiz local reconhecer os dois pares fechados em dias diferentes. O main anexo herdava incondicionalmente no vão de 0 a 6 h. Reproduzi o caso A em memória, com um único motor e sem mapa de virada. O par de **480 min** passa a entrar no dia 21, na competência 12, onde o trecho antigo o excluía. [app/ponto/motor_calculo_v2.py:2590](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/motor_calculo_v2.py:2590) · [app/ponto/tests/test_ramo2_heranca_vao.py:53](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/tests/test_ramo2_heranca_vao.py:53)

- **Vínculo único real ou dia sem entrada no mapa:** `.get(_dia)` devolve `None`. **Fatia única ou janela de um dia:** pode devolver as duas respostas, pois a busca alcança o vínculo vizinho. O selo Espelho prova a diferença de **300 para 0 min** nesse recorte. O GET chega à mesma apuração pela janela visual. O recálculo por evento de um dia aciona a competência inteira do fato. [app/ponto/services/fechamento.py:274](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:274) · `app/ponto/services/fechamento.py:376` · `app/ponto/tests/test_ramo2_heranca_vao.py:212` · `app/ponto/views.py:162` · `app/ponto/services/espelho.py:1273` · `app/ponto/services/fechamento.py:2015`

**(c) BLOQUEIA — há caminhos que divergem na virada.**

- **Escrita e leitura.** Só `apurar_por_fatia` escreve `_turnos_na_virada`, antes de chamar o motor, e o apaga no `finally`. Só `MotorBase.calcular_mes` lê o atributo. GET, PDF e fechamento chegam a ele por `apurar_por_fatia`, com alimentações diferentes. `app/ponto/services/fechamento.py:389` · `app/ponto/services/fechamento.py:402` · `app/ponto/services/fechamento.py:412` · `app/ponto/motor_calculo_v2.py:2570` · `app/ponto/motor_calculo_v2.py:2601` · `app/ponto/services/espelho.py:1204` · `app/relatorios/pdf_espelho.py:419` · `app/ponto/services/fechamento.py:922`
- **PDF do Espelho.** O cálculo de totais carrega células só da janela pedida. Se o vínculo ativo também cobre a véspera, `carregar_dono` aceita esse vínculo por vigência e pula a busca da célula da véspera. O Espelho carrega essa célula e usa a geradora. Reproduzi em memória, com os insumos das duas portas sobre a mesma fatia, **300 min no caminho do PDF e 0 no do Espelho**. As linhas diárias do PDF vêm do Espelho. Em período livre, os totais vêm da apuração própria do PDF. `app/relatorios/pdf_espelho.py:354` · `app/relatorios/pdf_espelho.py:419` · `app/ponto/services/fechamento.py:274` · `app/escala/alimentacao.py:269` · `app/ponto/services/espelho.py:1087` · `app/relatorios/pdf_espelho.py:502` · `app/relatorios/pdf_espelho.py:598` · `app/relatorios/pdf_espelho.py:628`
- **Folha e TXT.** A folha passa o mapa composto ao `DiaPago`. Reproduzi uma cauda de **300 min** admitida pelo corte do dia 20 que Comercial e Turno Partido devolvem no mapa como dia 21, porque ambos consultam novamente o juízo local. A partição de folga trabalhada também pode reatribuir o dia no mapa sob condição de feriado. O TXT novo usa o recálculo mensal em leitura e monta as linhas com os mesmos objetos. A competência guardada usa o mensal gravado, e o PDF do TXT lê a exportação gravada. `app/ponto/motor_calculo_v2.py:2630` · `app/ponto/motor_calculo_v2.py:3146` · `app/ponto/motor_calculo_v2.py:3163` · `app/ponto/motor_calculo_v2.py:3523` · `app/ponto/motor_calculo_v2.py:3704` · `app/ponto/calculador/regras.py:427` · `app/ponto/services/fechamento.py:1380` · `app/ponto/services/dia_pago.py:197` · `app/folha/views.py:215` · `app/folha/views.py:276` · `app/ponto/services/fechamento.py:728` · `app/folha/views.py:845`
- **Cartório e `supra_juiz`.** O cartório recompõe o realizado da ata via `turnos_do_colab` e `realizado_do_dia`, por `data_turno`. O comando `supra_juiz` lê a ata lavrada e classifica esse realizado. O Espelho também recompõe o realizado por esse caminho. A atribuição do realizado pode, portanto, diferir da atribuição do motor. Divergência efetiva de ata ou veredito na frota **[nao verificado]**. `app/ponto/services/cartorio.py:1205` · `app/escala/utils.py:1952` · `app/escala/utils.py:2099` · `app/ponto/turnos.py:707` · `app/ponto/services/cartorio.py:759` · `app/ponto/management/commands/supra_juiz.py:129` · `app/escala/services/leitor_celula.py:423` · `app/ponto/supra_juiz.py:237` · `app/ponto/services/espelho.py:689`

**(d) SEM ACHADO — asserções dos casos pedidos.** Os casos 1–3 fixam pontas, dono e minutos nas duas competências e na janela conjunta. Espelho exige resultado vazio no dia 21. D exige 240 min em cada dia nos vãos de 0 h, 6 h e 6 h + 1 s, com e sem fatia. Em memória, com substitutos de Django e ORM, os **12 testes** do arquivo passaram. Com `_juizos=None`, **1–3 e Espelho falharam por asserção, com zero erros**, e D passou. No C7, a expectativa foi preservada e a fixture passou a declarar previsto zero. C7 passou também sem esse zero na rodada em memória. A cobertura do GET completo e o C7 com ORM real ficam **[nao verificado]**. `app/ponto/tests/test_ramo2_heranca_vao.py:102` · `app/ponto/tests/test_ramo2_heranca_vao.py:134` · `app/ponto/tests/test_ramo2_heranca_vao.py:155` · `app/ponto/tests/test_ramo2_heranca_vao.py:212` · `app/ponto/tests/test_feriado_um_juiz.py:1092`

**(e) BLOQUEIA — dois significados para o dia publicado.** O mesmo `resultado.dia_da_jornada` pode guardar o dia da herança no motor base e o dia do turno local nas subclasses. Há ainda um recorte por **data civil** no resumo do Espelho. Na reprodução, a cauda de 300 min atribuída ao dia 20 pelo motor base foi somada no dia 21 pelo resumo. No diff contei **0 `except` novos** e **2 `finally` novos**, para restaurar as células e limpar o mapa. O motor ficou em **18 → 18** tratadores. **0 leituras novas do relógio corrente e 0 novos juízes de pareamento**. O laço alterado decide a herança sobre respostas dos juízes existentes. `app/ponto/motor_calculo_v2.py:2601` · `app/ponto/motor_calculo_v2.py:2661` · `app/ponto/motor_calculo_v2.py:3163` · `app/ponto/motor_calculo_v2.py:3704` · `app/ponto/services/espelho.py:82` · `app/ponto/services/fechamento.py:394` · `app/ponto/services/fechamento.py:410` · `app/ponto/motor_calculo_v2.py:944`

**Provas de pouso pendentes.** O zero fora da virada em pista e sombra, a lista por colaborador nas viradas e o efeito sobre competências exportadas estão **[nao verificado]**. A guarda mostrada na cópia lista 09/2026 e a via de escrita consulta a guarda por competência. `app/ponto/services/fechamento.py:37` · `app/ponto/services/fechamento.py:1034`

## 29/11 18:11 · sessao a7ac7ac10323 · RAMO2-HERANCA-VAO · leitura · origem=Code

A fonte da virada é `escala.alimentacao.vinculo_do_dia`. O dump chama essa função com os vínculos e as células entregues pelo recálculo a `apurar_por_fatia`. Registra a data em que dois dias consecutivos têm vínculos efetivos distintos. A troca em `fim + 1` sai em um campo próprio e conta como **COM virada** na comparação, pois o motor pode atribuir a jornada à véspera, dentro da competência. [app/escala/alimentacao.py:228](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/escala/alimentacao.py:228) · [app/ponto/services/fechamento.py:274](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:274) · [app/ponto/services/fechamento.py:373](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:373) · [app/ponto/services/fechamento.py:922](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:922) · [app/ponto/motor_calculo_v2.py:2601](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/motor_calculo_v2.py:2601)

**Script 1 — dump.** Use `ROT = "antes"` com o main `c8fe9d364` e `ROT = "depois"` com a c6. Cada chamada de `SOMBRA_ARVORE=<árvore>/app bin/sombra.sh --rodar <script.py>` gera os dois meses. O caminho do módulo será `/app/ponto/motor_calculo_v2.py` nos dois contêineres. O comparador confere o MD5 da c6 com o da cópia disponível. O MD5 do main `c8fe9d364` fica **[nao verificado]**. O `echo` final do wrapper pode sair mesmo se o Python falhar. A confirmação do dump são as linhas `DUMP` emitidas pelo próprio script. [bin/sombra.sh:182](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/bin/sombra.sh:182) · [bin/sombra.sh:483](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/bin/sombra.sh:483)

```python
import hashlib
import json
from datetime import timedelta
from decimal import Decimal
from functools import partial
from pathlib import Path
from unittest.mock import patch

from django.db import connection, transaction

from escala.alimentacao import vinculo_do_dia, vinculo_do_dia_carregado
from folha.export import competencia_entregue
from ponto import motor_calculo_v2 as motor
from ponto.models import FechamentoMensal
from ponto.services import fechamento

ROT = "antes"
ANO = 2026
MESES = (11, 12)
EMPRESAS = (2, 3, 4)
UM_DIA = timedelta(days=1)


def fm_hash():
    tabela = connection.ops.quote_name(FechamentoMensal._meta.db_table)
    pk = connection.ops.quote_name(FechamentoMensal._meta.pk.column)
    digest = hashlib.md5()
    total = 0
    with connection.cursor() as cursor:
        cursor.execute(f"SELECT to_jsonb(fm)::text FROM {tabela} AS fm ORDER BY fm.{pk}")
        for (linha,) in cursor:
            digest.update(linha.encode("utf-8") + b"\n")
            total += 1
    return [total, digest.hexdigest()]


def codificar(valor):
    if isinstance(valor, Decimal) and valor.is_finite():
        return {"decimal": str(valor)}
    raise TypeError(f"Valor fora do contrato JSON: {type(valor).__name__}")


def observar(viradas, apurar, colab, ini, fim, batidas, escalas, celulas,
             montar_motor, **kwargs):
    # A alimentação vem do recálculo (ponto/services/fechamento.py:922).
    # O juiz é escala/alimentacao.py:228, chamado em fechamento.py:245 e :276.
    def dono(dia):
        vinculo = vinculo_do_dia(colab.pk, dia, escalas, celulas=celulas)
        if vinculo is None and dia in (ini - UM_DIA, fim + UM_DIA):
            vinculo = vinculo_do_dia_carregado(colab.pk, dia)
        return vinculo.pk if vinculo is not None else None

    anterior = dono(ini - UM_DIA)
    dias = []
    for deslocamento in range((fim - ini).days + 2):
        dia = ini + deslocamento * UM_DIA
        seguinte = dono(dia)
        if anterior is not None and seguinte is not None and anterior != seguinte:
            dias.append(dia)
        anterior = seguinte

    if colab.pk in viradas:
        raise RuntimeError(f"Apuração repetida para colab={colab.pk}")
    viradas[colab.pk] = {
        "janela": [ini.isoformat(), fim.isoformat()],
        "dias_virada": [dia.isoformat() for dia in dias if dia <= fim],
        "virada_borda_seguinte": dias[-1].isoformat() if dias and dias[-1] > fim else None,
    }
    return apurar(colab, ini, fim, batidas, escalas, celulas, montar_motor, **kwargs)


arquivo = Path(motor.__file__).resolve()
if arquivo != Path("/app/ponto/motor_calculo_v2.py"):
    raise RuntimeError(f"Motor fora de /app: {arquivo}")
motor_md5 = hashlib.md5(arquivo.read_bytes()).hexdigest()

with connection.cursor() as cursor:
    cursor.execute("SELECT current_database()")
    banco = cursor.fetchone()[0]
if banco != "sombra" or connection.schema_name != "juliani":
    raise RuntimeError(f"Banco/schema fora do ensaio: {banco}/{connection.schema_name}")

fm_antes = fm_hash()
por_mes = {}
with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    for mes in MESES:
        exportadas = [eid for eid in EMPRESAS if competencia_entregue(eid, mes, ANO)]
        if exportadas:
            raise RuntimeError(f"{mes:02d}/{ANO} exportada nas empresas {exportadas}")

    apurar_real = fechamento.apurar_por_fatia
    for mes in MESES:
        dados = {}
        for eid in EMPRESAS:
            universo = set(fechamento.universo_da_competencia(mes, ANO, eid)
                           .order_by().values_list("pk", flat=True))
            viradas = {}
            with patch.object(fechamento, "apurar_por_fatia",
                              partial(observar, viradas, apurar_real)):
                mensal = fechamento.recalcular_fechamento_mes(
                    mes, ANO, empresa_id=eid, somente_leitura=True, propagar_falha=True,
                )
            if set(mensal) != universo or set(viradas) != universo:
                raise RuntimeError(
                    f"Universo incompleto em {mes:02d}/{ANO}, empresa={eid}: "
                    f"mensal={sorted(universo ^ set(mensal))} "
                    f"apuração={sorted(universo ^ set(viradas))}"
                )
            for cid, campos in mensal.items():
                if str(cid) in dados:
                    raise RuntimeError(f"Colaborador duplicado: {cid}")
                dados[str(cid)] = {"empresa": eid, "campos": campos, **viradas[cid]}
        por_mes[mes] = dados
    transaction.set_rollback(True)

fm_depois = fm_hash()
if fm_antes != fm_depois:
    raise RuntimeError(f"FechamentoMensal divergiu: {fm_antes} / {fm_depois}")

dumps = {}
for mes, dados in por_mes.items():
    dumps[mes] = json.dumps(
        dict(rotulo=ROT, mes=mes, ano=ANO, empresas=EMPRESAS, banco=banco,
             motor_md5=motor_md5, arquivo=str(arquivo), fm_antes=fm_antes,
             fm_depois=fm_depois, colabs=len(dados), dados=dados),
        default=codificar, allow_nan=False, sort_keys=True, ensure_ascii=False,
    )

for mes, conteudo in dumps.items():
    destino = Path(f"/sombra/herancadiff_{ROT}_{mes:02d}.json")
    with destino.open("x", encoding="utf-8") as saida:
        saida.write(conteudo + "\n")
    print(f"DUMP {destino} banco={banco} colabs={len(por_mes[mes])} "
          f"motor_md5={motor_md5} FM antes={fm_antes} depois={fm_depois}")
```

**Script 2 — comparação.** Rode da raiz com `python3 logs/sombra/herancadiff_compara.py antes depois`. A saída é `1` se houver mudança **SEM virada**, divergência de universo ou contexto, FM alterado ou divergente entre as bases, ou falha na conferência dos motores. A regra do zero é a do aval fornecido **[nao verificado]**.

```python
import argparse
import json
from pathlib import Path

ANO = 2026
MESES = (11, 12)
EMPRESAS = [2, 3, 4]
ARQUIVO_MOTOR = "/app/ponto/motor_calculo_v2.py"
MD5_C6 = "bf4b2162956afdf033b76f4ed7654784"


def ler(rotulo, mes):
    caminho = Path("logs/sombra") / f"herancadiff_{rotulo}_{mes:02d}.json"
    with caminho.open(encoding="utf-8") as entrada:
        dump = json.load(entrada)
    if (dump["rotulo"], dump["ano"], dump["mes"], dump["empresas"]) != (
        rotulo, ANO, mes, EMPRESAS,
    ):
        raise ValueError(f"Identificação incorreta: {caminho}")
    if dump["banco"] != "sombra" or dump["arquivo"] != ARQUIVO_MOTOR:
        raise ValueError(f"Banco ou módulo fora da sombra: {caminho}")
    if dump["colabs"] != len(dump["dados"]) or not dump["dados"]:
        raise ValueError(f"Universo vazio ou contagem inválida: {caminho}")
    return dump


def comparar(mes, antes, depois):
    dados_a = antes["dados"]
    dados_d = depois["dados"]
    ids_a, ids_d = dados_a.keys(), dados_d.keys()
    mesmo_universo = ids_a == ids_d
    fm_a = antes["fm_antes"] == antes["fm_depois"]
    fm_d = depois["fm_antes"] == depois["fm_depois"]
    mesmo_fm_base = antes["fm_antes"] == depois["fm_antes"]
    motores_diferem = antes["motor_md5"] != depois["motor_md5"]
    c6_confere = depois["motor_md5"] == MD5_C6

    print(f"\n{mes:02d}/{ANO}")
    print(f"FM intacto ANTES={fm_a} DEPOIS={fm_d} FM-base igual={mesmo_fm_base}")
    print(f"motor_md5 ANTES={antes['motor_md5']} ({antes['arquivo']}) "
          f"DEPOIS={depois['motor_md5']} ({depois['arquivo']}) "
          f"diferem={motores_diferem} c6_confere={c6_confere}")
    print(f"Universo ANTES={len(ids_a)} DEPOIS={len(ids_d)} IDs iguais={mesmo_universo}")
    if not mesmo_universo:
        print(f"IDs só ANTES={sorted(ids_a - ids_d, key=int)} "
              f"só DEPOIS={sorted(ids_d - ids_a, key=int)}")

    grupos = {"SEM virada": [], "COM virada": []}
    metadados = ("empresa", "janela", "dias_virada", "virada_borda_seguinte")
    contexto_divergente = []
    ausente = {"campo_ausente": True}

    for cid in sorted(ids_a & ids_d, key=int):
        a, d = dados_a[cid], dados_d[cid]
        contexto_a = {chave: a[chave] for chave in metadados}
        contexto_d = {chave: d[chave] for chave in metadados}
        if contexto_a != contexto_d:
            contexto_divergente.append(dict(id=int(cid), antes=contexto_a, depois=contexto_d))

        campos_a, campos_d = a["campos"], d["campos"]
        mudancas = []
        for campo in sorted(campos_a.keys() | campos_d.keys()):
            valor_a = campos_a.get(campo, ausente)
            valor_d = campos_d.get(campo, ausente)
            if json.dumps(valor_a, sort_keys=True) != json.dumps(valor_d, sort_keys=True):
                mudancas.append(dict(id=int(cid), campo=campo, antes=valor_a, depois=valor_d))

        if mudancas:
            tem_virada = d["dias_virada"] or d["virada_borda_seguinte"]
            grupo = "COM virada" if tem_virada else "SEM virada"
            grupos[grupo].append(dict(id=int(cid), **contexto_d, mudancas=mudancas))

    for grupo, colaboradores in grupos.items():
        print(f"{grupo}: {len(colaboradores)} colaboradores com mudança")
        for colaborador in colaboradores:
            print(json.dumps(colaborador, ensure_ascii=False, sort_keys=True))
    for divergencia in contexto_divergente:
        print("Contexto de vínculo divergente", json.dumps(divergencia, sort_keys=True))

    return all((fm_a, fm_d, mesmo_fm_base, motores_diferem, c6_confere, mesmo_universo,
                not contexto_divergente, not grupos["SEM virada"]))


parser = argparse.ArgumentParser()
parser.add_argument("antes")
parser.add_argument("depois")
args = parser.parse_args()

resultados = []
motores = set()
for mes in MESES:
    a, d = ler(args.antes, mes), ler(args.depois, mes)
    resultados.append(comparar(mes, a, d))
    motores.add((a["motor_md5"], d["motor_md5"]))
if len(motores) != 1:
    print("Os MD5 de um mesmo lado variam entre competências.")
    resultados.append(False)

raise SystemExit(0 if all(resultados) else 1)
```

**Fora do escopo.** O DIFF cobre o dicionário mensal devolvido pelo serviço nas competências 11 e 12 de 2026, empresas 2, 3 e 4. Ficam fora a competência 10, os GETs do Espelho e do PDF, o TXT exportado e a lavratura de `DiaPago`. A lista de viradas dá o contexto do colaborador. Atribuir cada diferença mensal a um dia específico fica **[nao verificado]**. O dump aborta se o juiz de entrega identificar competência exportada no escopo. `propagar_falha=True` relança falhas do colaborador tratadas pelo laço do serviço. [app/ponto/services/fechamento.py:591](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:591) · [app/ponto/services/fechamento.py:1464](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:1464) · [app/ponto/services/fechamento.py:1952](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:1952) · [app/folha/export.py:661](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/folha/export.py:661) · [app/ponto/urls.py:10](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/urls.py:10) · [app/relatorios/urls.py:29](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/relatorios/urls.py:29)

Execução com Django e banco, DIFF em pista e sombra, zero fora das viradas e lista real por colaborador **[nao verificado]**.

## 29/11 18:10 · sessao fd6d4225b2e1 · PISTA3-CHROMIUM-SAI · verificador · origem=Code

### (a) SEM ACHADO

A c1 cobre todas as promessas dos comandos que hoje passam pelo fd 3. `Target.createTarget`, `Target.attachToTarget`, `Emulation.setDeviceMetricsOverride`, `Runtime.enable`, `Runtime.addBinding`, `Fetch.enable` e `Page.navigate` têm `await`. `Fetch.enable` é condicional, mas o `await` está no próprio ramo que envia o comando. `Fetch.fulfillRequest` e `Fetch.failRequest` passam pelo mesmo `.catch()`, inclusive sem `urlRecarga`. Esse é o único `.catch()` dos comandos CDP. `smoke_feriado_chromium.js:74–111,114–139`

### (b) BLOQUEIA

O `exit(0)` durante o `finally` preserva o JSON que o Node já escreveu. O `exit(0)` antes do `finally` marca rc 1. A guarda usa `encerrando`, que também fica verdadeiro quando a limpeza começa por falha ou prazo. Nesses caminhos, o JSON de falha é o que leva à reprovação pelo juiz Python. `smoke_feriado_chromium.js:35–56,126–156` · `test_smoke_clique_feriado_vira_trabalho.py:574–586`

O lançador aceita `smokeRegistra` pelo nome e por `pronto` truthy, sem conferir sessão, contexto de execução ou documento. Para ausência, `recargaSolicitada` é marcada ao interceptar o pedido do documento, antes da resposta. O juiz de ausência ainda cobra a URL, as medidas e `pronto is True`. No feriado comum, JSON truncado falha no parse e um objeto sem os campos esperados falha na comparação. Um objeto de outro contexto com todos os valores esperados pode passar. `smoke_feriado_chromium.js:59–79,92–111` · `test_smoke_clique_feriado_vira_trabalho.py:579–586` · `test_smoke_clique_ausencia_efeito.py:165–192`

**Os dois MORDE podem dar verde sem medir.** No modelo CDP, um quadro de outra sessão com apenas `pronto: true` e o `motivo` esperado saiu com rc modelado 0. No juiz Python da cópia, confirmei em memória que os dois MORDE passam com JSON parcial. Também passam com um motivo diferente se a frase esperada estiver apenas no console, porque o regex examina a mensagem inteira da asserção e a checagem do motivo vem antes de `pronto` e das medidas. Ocorrência em Chromium real ou na pista: [nao verificado]. `smoke_feriado_chromium.js:70–72,142–156` · `test_smoke_clique_feriado_vira_trabalho.py:579–586,606–620,764–769` [nao verificado]

### (c) BLOQUEIA

No modelo em memória, reconstruí o blob anterior `2016d6508` do diff e conferi seu hash. O filho respondeu a `Page.navigate`, deixou os dois Fetch pendentes, enviou `pronto` e saiu 0 no SIGTERM. A base escreveu o JSON intacto e deixou escapar duas rejeições `Chromium encerrou (0)`, com rc modelado 1. A c1 deu rc modelado 0. Recolocar o `.catch()` sob `if (urlRecarga)` restaurou as duas rejeições e o rc modelado 1. A saída antecipada da c1 também deu o rc 1 e o motivo esperados no modelo. `smoke_feriado_chromium_controlado.js:22–41` · `smoke_feriado_chromium.js:35–56,74–79,142–156` · `test_smoke_feriado_chromium.py:14–49`

A execução com Node real no commit `c8fe9d364` e no mutante segue [nao verificado]. O teste cobra rc 0 como primeira asserção, então qualquer rc 1 também o deixa vermelho. Para fechar o RED-CERTO, a evidência precisa mostrar o JSON intacto e a rejeição solta no stderr da base e do mutante. `test_smoke_feriado_chromium.py:16–39` · `app/docs/PROMPTS.md:3224–3225`

### (d) SEM ACHADO

A c1 acrescenta **0 `except`, 0 `try/catch` e 0 `.catch()` vazio**. O `.catch()` existente ganhou cobertura. Durante a medição, encaminha a rejeição a `falha()`. Na limpeza, a rejeição do próprio `exit` já consta no diagnóstico, e outra rejeição Fetch vai ao stderr sem alterar o veredito já escrito. Os relógios novos só calculam a idade dos pendentes. O teste novo tem teto de 10 s. Seguem os 30 s da espera por `fim` e os 120 s externos dos dois smokes. Setup, navegação e recolhimento do filho continuam sem prazo próprio no Node. `smoke_feriado_chromium.js:45–56,74–88,114–155` · `test_smoke_feriado_chromium.py:16–20` · `test_smoke_clique_feriado_vira_trabalho.py:571–574` · `test_smoke_clique_ausencia_efeito.py:161–165` [nao verificado]

### (e) SEM ACHADO

- **Stdout, JSON e rc.** A página produz as medidas via `smokeRegistra`. O Node lê o evento no fd 4, escreve o JSON no stdout e marca rc 1 quando recebe `exit(0)` antes do `finally`. O Python captura o retorno e os fluxos, cobra rc 0 e lê o JSON. O teste controlado também lê o JSON e cobra rc 1 na saída antecipada. `test_smoke_clique_feriado_vira_trabalho.py:129–133,571–586` · `smoke_feriado_chromium.js:46–72,142–156` · `test_smoke_clique_ausencia_efeito.py:161–173` · `test_smoke_feriado_chromium.py:22–49` [nao verificado]
- **Stderr.** O filho escreve no próprio stderr. O Node encaminha esse fluxo e acrescenta `smoke-cdp`. O Python do feriado seleciona `:ERROR:CONSOLE` para o juiz. O teste controlado lê o aviso de SIGTERM e os eventos `smoke-cdp`. `smoke_feriado_chromium_controlado.js:22–24` · `smoke_feriado_chromium.js:18–24,41–56,74–79,152–155` · `test_smoke_clique_feriado_vira_trabalho.py:571–586` · `test_smoke_feriado_chromium.py:30–41` [nao verificado]
- **Perfil.** Python cria e limpa o diretório temporário pai. Node calcula `<temporário>/perfil` e o passa no `--user-data-dir`. O Chromium é o leitor e escritor esperado do perfil. Arquivos internos, dono efetivo e uso na pista: [nao verificado]. `test_smoke_clique_feriado_vira_trabalho.py:561–573` · `test_smoke_clique_ausencia_efeito.py:152–164` · `smoke_feriado_chromium.js:18–23`

## 29/11 18:09 · sessao b14c7504a1e9 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Corrigi apenas a fixture do [RED_4](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/ponto/tests/test_csf_turno_sem_marcos.py:272). O diff preserva todas as asserções anteriores e acrescenta **0 `except`**.

**Por que `cods[DIA]` saía vazio.** No recorte da pista, `carimbar.assert_not_called()` e `csf_competencia_protegida == 1` passaram antes da falha em `cods`. Isso situa a falha depois da classificação inicial e do veto. A primeira passada encontrou a célula com DNA, a ata corrente com a saída provada e a pergunta ligada à célula. F6 leu a data gravada da pergunta e K6 reconheceu a 09 entregue. A versão da regra entra na impressão da célula. `5f1260bfa:app/ponto/tests/test_csf_turno_sem_marcos.py:292–294`, `ponto/services/cartorio.py:973–990,1488–1494,1559–1583`, `chamados/services/fio.py:1470,1513–1523`, `chamados/services/vigia_fio.py:849`.

O passo que faltava na fixture era **segurar o chamado na reconciliação ordinária**. A ata completa libera a premissa do fechamento. A guarda do chamado pula perguntas de competência entregue e, como a fixture só tinha a pergunta da 09, permite fechar. O cartório enfileira a célula em `rejulgar`. A segunda passada já lê o chamado resolvido, classifica sem protesto e sobrescreve `cods[DIA]` com `[]`. Essa sequência foi rastreada pelo código. O anexo mostra o resultado final da pista. `chamados/juizes.py:554–567`, `chamados/models.py:383–404,436–440,670–674,804`, `ponto/services/cartorio.py:1087–1091,1474,1583,1684–1697`, `ponto/supra_juiz.py:476–484`.

**Cura da fixture.** Acrescentei uma pergunta factual de volta do intervalo, sem resposta, datada de novembro e ancorada no mesmo chamado de turno. Esse chamado pode atender os dois motivos. Enquanto a célula acusa, C6 mantém a nova pergunta viva e a guarda ordinária recusa o fechamento. A fixture confere esse plano e também confere que a pergunta de saída continua gravada em `17/09`, ligada à célula de `01/11`. A checagem da lavra vem antes do acesso a `cods[DIA]`, para o mutante cair pelo congelamento de novembro. `chamados/models.py:393–414,4174–4186`, `chamados/juizes.py:1554–1558`, `ponto/tests/test_csf_turno_sem_marcos.py:248–250,272–285,299–313`.

**Quem escreve e quem lê**

| Dado | Escritor → leitor |
|---|---|
| Célula, batidas e ata | A fixture cria a célula com DNA, insere as batidas, recompõe o turno e lavra a ata inicial. O cartório lê a célula e as batidas apuráveis, monta a ata corrente e grava a nova lavra pela porta da célula. `ponto/tests/test_csf_turno_sem_marcos.py:63–97`, `ponto/nucleo.py:40–59`, `ponto/services/cartorio.py:1246–1250,1525–1530,1972–1998`, `ponto/portas/celula.py:1127–1135,1231–1238`. |
| Perguntas e datas | A fixture cria as perguntas e monta o legado com `update(data_evento=…)` na pergunta da saída. O cartório lê pela FK da célula e F6 relê a data gravada. A guarda ordinária lê pela âncora no chamado. O E2 relê após o evento e exclui células que acusam. `ponto/tests/test_csf_turno_sem_marcos.py:85–89,247–248,275–281`, `ponto/services/cartorio.py:1572–1575`, `chamados/services/fio.py:1513–1523`, `chamados/models.py:349–387`, `chamados/reconciliador.py:747–762,1515`. |
| TXT e retrato da 09 | A fixture cria as duas linhas. K6 lê a exportação vigente pela janela da empresa. O teste relê as duas fotos após o consumidor. `ponto/tests/test_csf_turno_sem_marcos.py:241–246,287–292,326–331`, `chamados/services/vigia_fio.py:849–855`, `folha/export.py:693–699`. |

**RED → mutante.** Sobre a c12, restaurar `csf_protegidos` compartilhado entre passadas e, depois de incrementar o contador do veto, executar `csf_protegidos.add(data)`, retirar a ata corrente de `_tl.atas` e dar `continue`. Restaurar os pulos nas passadas seguintes e a supressão da precedência no avulso. Mantêm-se o seletor de perguntas e o veto da c12. `718558cc5:app/ponto/services/cartorio.py:1046,1202,1289,1450,1581,2205`, `ponto/services/cartorio.py:1572–1576`.

Os **14 testes em memória passaram**. Com esse mutante em memória, o caso avulso deu `FAILED (failures=1)`, sem erro, na asserção de `julgada_em` com a mensagem `o veto da composição permite a lavra do fato novo`. No RED_4 ORM, a falha esperada é `o veto ainda permite a lavra ordinária de novembro`, após o contador de proteção chegar a 1. Verde ORM, saída do mutante ORM, suíte integral e produção **[nao verificado]**. `ponto/tests/test_adesao_cartorio_memoria.py:213,428–432`, `ponto/tests/test_csf_turno_sem_marcos.py:299–305`.

**Comando para o Code rodar na pista** (`config/settings/ci.py:6–18,40`, `ponto/tests/test_csf_turno_sem_marcos.py:228`)

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -B manage.py test \
  ponto.tests.test_csf_turno_sem_marcos.CsfTurnoSemMarcosTest.test_RED_4_pergunta_protegida_fica_guardada_com_a_competencia_09 \
  --settings=config.settings.ci --noinput
```

## 29/11 18:04 · sessao 09c5cbf5c69b · FERIADO-L097-MOTOR · verificador · origem=Code

**FERIADO-L097-MOTOR c15 — FILA de prova.** Os quatro bloqueios da c14 foram curados no caminho das novas lavras. Comparei as duas cópias pelos arquivos e pelos blobs do anexo. Os quatro arquivos do delta conferem e `motor_calculo_v2.py` é idêntico byte a byte. Ancestralidade Git, incidência em produção e DIFF das frotas 10/11 **[nao verificado]**. `diff.patch:1`, `leis_do_fim_da_tarde_2911_1630.txt:1`.

## (a) Os quatro BLOQUEIA da c14

| Bloqueio | Veredito |
|---|---|
| Derivação paralela do alcance | **SEM ACHADO no caminho da c15.** A composição concatena as publicações das fatias. O espelho agrupa por data e transporta cada registro, inclusive pontas idênticas. Caiu a projeção que cruzava data, mapa privado e `eh_feriado`. A remoção vale para a classe inteira. `diff.patch:1`, `app/ponto/services/fechamento.py:119`, `app/ponto/services/fechamento.py:354`, `app/ponto/services/espelho.py:409`, `app/ponto/services/espelho.py:766`. |
| 12x36 fora do escopo do `!` | **SEM ACHADO.** A guarda continua excluindo todo ciclo em `CICLOS_FERIADO_SIMPLES`. O retrato aplica a mesma regra de vigência a qualquer ciclo. Em memória, 12x36 com e sem recusa revogada deu 0 min pagos, 240 min fora, `sem_decisao` e 1 pendente. `app/ponto/motor_calculo_v2.py:1645`, `app/ponto/motor_calculo_v2.py:3818`, `app/ponto/services/he_pendente_lavrado.py:96`, `app/ponto/tests/test_feriado_l097_c11.py:260`. |
| Estado com dois significados | **SEM ACHADO nas linhas novas.** Todo `estado` vem do mapa de vigentes da medição. `sem_decisao`, `pendentes` e `numerador` seguem essa fonte. **FILA para foto herdada da c14.** Em memória, a relavra parcial conservou `nao/0` de outra pessoa e incluiu `sem_decisao/1` na linha nova. O total foi 1 pendente em 2 dias. A classe fica corrigida nas linhas produzidas pela c15 e uma foto inteira é refeita pelo próximo lote. Existência de foto c14 em produção **[nao verificado]**. `app/ponto/services/he_pendente_lavrado.py:102`, `:114`, `:118`, `:226`, `:241`, `:295`, `:300`. |
| Extensão da foto C5/C6 | **SEM ACHADO no contrato.** A foto com recusa vigente continua exigindo `nao/0`. Após revogação, o helper comum exige `sem_decisao/1`, os mesmos 240 min e a ponta completa. O código aplica isso no lote, na relavra e na projeção do seco. Execução dos integrados **[nao verificado]**. `app/ponto/tests/test_feriado_um_juiz_porta.py:874`, `:882`, `:936`, `:975`, `:1015`, `:1034`, `app/ponto/services/he_pendente_lavrado.py:167`, `:215`, `:295`. |

## (b) Lista lida por cada peça

**SEM ACHADO na fonte das pontas de dia inteiro.** Espelho, tela, PDF do cartão e portão usam `he_fora_da_janela` de `montar_dias`. O retrato copia essas pontas, e a Gestão e seu PDF leem os minutos da foto. O portão mede ao vivo, usa a mesma soma por dia que o retrato e aplica o filtro de competência, limite e decisão vigente. O TXT emitido lê as rubricas do `FechamentoMensal`. A projeção removida era o leitor que voltava a `eh_feriado` e aos mapas privados. `app/ponto/services/espelho.py:766`, `:795`, `app/ponto/services/he_pendente_lavrado.py:71`, `:84`, `:96`, `app/templates/ponto/espelho.html:189`, `app/relatorios/pdf_espelho.py:598`, `:935`, `app/ponto/views.py:865`, `app/folha/porta_export.py:181`, `:231`, `:483`, `:696`, `app/folha/export.py:437`, `:836`, `diff.patch:1`.

**FILA — paridade entre atos.** Os leitores compartilham o caminho de montagem, com medições e recortes próprios. O PDF usa `ate_ontem`, o portão usa `hoje` e o retrato pede `fim`. Há uma segunda guarda de apresentação, já na base, por `janela_he_ativa` e `janela_he_desde`. Em memória, ao injetar publicação de 240 min e cadastro da tela desligado, o montador suprimiu a ponta. Ocorrência dessa divergência na operação **[nao verificado]**. As pontas com marco têm ainda o caminho preexistente de grade e relato. `app/relatorios/pdf_espelho.py:596`, `app/ponto/services/he_pendente_lavrado.py:84`, `app/folha/porta_export.py:483`, `app/ponto/motor_calculo_v2.py:1536`, `app/ponto/services/espelho.py:742`, `:747`, `:760`, `:766`, `diff.patch:1`.

## (c) Escopo literal do `!`

**SEM ACHADO.** Zero alterações no motor no delta c15. O item 1 das 16:30 cobre a guarda `self._he_decisoes is not None` e o loader que leva a recusa revogada do sistema como `nao`. Fora do motor, o delta remove a extensão da c14 no espelho e restaura no retrato a regra de pendência por decisão vigente. A prova exigida pelo `!` no RED `:601` e nas frotas 10/11 segue **[nao verificado]**. `diff.patch:1`, `leis_do_fim_da_tarde_2911_1630.txt:1`, `app/ponto/motor_calculo_v2.py:1577`, `:1645`, `app/docs/PROMPTS.md:1226`, `app/ponto/tests/test_feriado_um_juiz_porta.py:601`.

## (d) Teste afrouxado [nao verificado]

**SEM ACHADO.** As trocas no helper são `estado` de `nao` para `sem_decisao` e ambos os contadores de 0 para 1. O item 2 das 14:50 remete ao aval de 14/10, cuja frase literal é “a recusa perde efeito com trilha (antes/depois, motivo) e o dia volta a pendente”. Permanecem as asserções de 240 min, zero pago após revogar, 4 h após o ato do ADMIN, rollback, igualdade seco/apply e carimbos. `leis_da_tarde_2911_1450.txt:1`, `app/docs/PROMPTS.md:1226`, `app/ponto/tests/test_feriado_um_juiz_porta.py:882`, `:908`, `:920`, `:959`, `:1016`, `:1035`.

## (e) Exceções, relógio e mordida

- **SEM ACHADO — exceções e REDs.** A comparação por AST contou **0 `except` novos**. Os 9 testes sem banco passaram. Os 3 REDs da c15 deram **4 falhas de asserção** sobre a base, contando subcasos. Em memória, retirar a guarda do ciclo, repor `eh_feriado`, sobrescrever ponta do mesmo dia, restaurar a precedência do estado da c14 e gravar `dias` no numerador falharam nas asserções correspondentes. A trava tardia também falhou na ordem dos eventos. `diff.patch:1`, `app/ponto/tests/test_feriado_l097_c11.py:269`, `:275`, `:297`, `:299`, `:316`, `:325`, `:441`.
- **FILA — selo O273.** O selo original passou e o acesso cru por alias de importação caiu em `AssertionError`. O mesmo acesso por alias de atribuição passou. `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:529`, `:533`, `:539`, `:556`.
- **FILA — borda do relógio e banco.** Zero novas leituras de relógio. Cada `apurar` captura seu instante, então revisão, publicação e retry podem atravessar uma borda em instantes distintos. A relavra individual captura o seu após a trava. Efeito na virada, `NOWAIT` real, RED `:601`, integrados C4/C5/C6 e diffs de frota **[nao verificado]**. `diff.patch:1`, `app/ponto/services/he_pendente_lavrado.py:135`, `:207`, `:226`, `:292`, `:297`, `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:400`, `app/ponto/tests/test_feriado_um_juiz_porta.py:601`, `leis_do_fim_da_tarde_2911_1630.txt:1`.

## (f) Quem escreve e quem lê

| Campo | Escritor → leitores |
|---|---|
| `estado` | A porta `_gravar` escreve `DecisaoHE.estado`. Revogar escreve a marca e `vigentes()` a consulta. O motor lê o estado pelo loader do `!`. Lote e relavra alimentam `_linha_do_colaborador`, que escreve `detalhe.colabs[].dias[].estado`, lido pelo contador da linha. Gestão e espelho projetam o estado vigente para exibição. Central e portão consultam o mesmo mapa vigente. `app/ponto/portas/he.py:65`, `:75`, `:420`, `app/ponto/models.py:1282`, `app/ponto/motor_calculo_v2.py:1577`, `app/ponto/services/he_pendente_lavrado.py:102`, `:114`, `:215`, `:295`, `app/ponto/services/gestao_he.py:92`, `:302`, `:502`, `app/ponto/services/espelho.py:949`, `app/folha/porta_export.py:697`. |
| `sem_decisao` | `_linha_do_colaborador` escreve a contagem da foto e `_totais_do_retrato` a lê. `enriquecer` escreve a contagem da visão vigente, inclusive após filtros. Tela e PDF da Gestão leem essa visão. `app/ponto/services/he_pendente_lavrado.py:114`, `:118`, `app/ponto/services/gestao_he.py:305`, `:369`, `:389`, `app/templates/ponto/gestao_he.html:127`, `app/ponto/views.py:865`. |
| `pendentes` | `_totais_do_retrato` escreve o total no lote e na relavra. `lavrar` e o comando do lote leem. A Central calcula seu total sobre os dias da foto e as vigentes atuais. `app/ponto/services/he_pendente_lavrado.py:118`, `:181`, `:241`, `:307`, `app/ponto/management/commands/lavrar_he_pendente.py:38`, `app/ponto/services/gestao_he.py:493`, `:502`. |
| `numerador` | `lavrar` grava `pendentes` no `MetricaSnapshot` pelo mesmo escritor no lote e na relavra. O RED inspeciona o valor entregue ao ORM. `ler` devolve o detalhe e o carimbo. Consumidor direto do numerador desta métrica em produção **[nao verificado]**. `app/ponto/services/he_pendente_lavrado.py:236`, `:247`, `:251`, `:311`, `app/ponto/tests/test_feriado_l097_c11.py:325`. |
| `he_fora_da_janela` | `montar_dias` escreve. Retrato, ponta pequena, tela, PDF do cartão e portão leem a lista ou sua soma. `app/ponto/services/espelho.py:795`, `app/ponto/services/he_pendente_lavrado.py:71`, `:99`, `app/ponto/services/ponta_pequena.py:72`, `app/templates/ponto/espelho.html:189`, `app/relatorios/pdf_espelho.py:935`, `app/folha/porta_export.py:190`. |
| `dias_sem_previsto_fora_da_janela` | O motor escreve `dia/hora/minutos` e publica no resultado. `apurar_por_fatia` concatena. O montador e o calculador leem. `app/ponto/motor_calculo_v2.py:1665`, `:2920`, `app/ponto/services/fechamento.py:119`, `:354`, `app/ponto/services/espelho.py:409`, `app/ponto/calculador/alimentacao.py:74`, `:521`. |

**SEM ACHADO — segundo juiz, segundo escritor persistente e ordem de trava no delta.** `vigentes()` responde pela vigência e o motor pelo alcance financeiro. Lote e relavra gravam pelo mesmo `lavrar`. No lote, a trava do retrato antecede leitura, medição, reconferência e publicação. Na revogação, a ordem exercitada em memória é decisão → mensal → `DiaPago` → retrato. As ressalvas de derivação paralela e de estado herdado estão em (b) e (a). `app/core/juizes.py:319`, `app/ponto/models.py:1282`, `app/ponto/services/he_pendente_lavrado.py:222`, `:266`, `:308`, `app/ponto/portas/he.py:490`, `:525`, `app/ponto/tests/test_feriado_l097_c11.py:399`, `:441`.

## 29/11 18:04 · sessao ec1b88cc068c · PISTA3-CHROMIUM-SAI · construtor · origem=Code

Implementei a cura c1 em quatro arquivos da cópia. O lançador observa as promessas de ambos os comandos Fetch e marca o encerramento antes de `kill()`. Uma saída 0 durante a limpeza preserva o único JSON já aceito. Para a saída 0 antes de `pronto`, explicitei a falha com retorno 1 do Node e preservei o JSON com o motivo. `app/core/tests/smoke_feriado_chromium.js:45–56,74–79,142–156`

**RED e mutantes**

| Caso | Resultado no V8 com pipes simulados | Mutante |
|---|---|---|
| Fetch pendente durante a limpeza | Base com rc modelado 1 e duas rejeições não observadas. Cura com rc modelado 0, JSON único intacto e os dois Fetch no diagnóstico de saída. | Recolocar o `.catch()` sob `if (urlRecarga)` reproduziu as duas rejeições e o rc modelado 1. `app/core/tests/test_smoke_feriado_chromium.py:22–41` |
| Saída 0 antes de `pronto` | Base com rc modelado 0 e JSON de falha. Cura com rc modelado 1 e `DevTools: Chromium encerrou (0)`. | Trocar a guarda de saída prematura por `if (codigo === 0) return;` devolveu rc modelado 0 e suprimiu o JSON. `app/core/tests/test_smoke_feriado_chromium.py:43–49` |

**Arquivos, escritores e leitores**

| Arquivo tocado | Escrita e leitura |
|---|---|
| `app/core/tests/smoke_feriado_chromium.js` | Node escreve comandos no fd 3 e lê respostas e eventos do filho no fd 4. O envio grava `id`, `method` e `enviadoEm` no mapa. O `exit` lê o mapa e escreve no stderr `codigo`, `sinal` e os pendentes com `idadeMs`. O `finally` lê `motivoFim` e registra a etapa e o motivo no stderr. O Node escreve o veredito no stdout. `app/core/tests/smoke_feriado_chromium.js:40–88,142–156` |
| `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py` | Python captura o retorno e os dois fluxos. A asserção de retorno exibe stdout e stderr. O juiz lê as medidas do stdout e os erros de console selecionados do stderr. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571–586` |
| `app/core/tests/smoke_feriado_chromium_controlado.js` | O filho lê o modo no ambiente e os comandos no fd 3. Escreve respostas, pausas Fetch e `pronto` no fd 4, além do recebimento de SIGTERM no fd 2. `app/core/tests/smoke_feriado_chromium_controlado.js:6–41` |
| `app/core/tests/test_smoke_feriado_chromium.py` | O teste escreve o modo no ambiente e o JSON de respostas no fd 0 do Node. Lê o retorno, o veredito e o diagnóstico capturados. `app/core/tests/test_smoke_feriado_chromium.py:14–49` |

Novos tratamentos de exceção no diff, **0 `except`, 0 `try/catch`, 0 `.catch()`**. O `.catch()` existente passou a observar toda resposta Fetch. Durante a medição, encaminha o erro a `falha()`. Durante a limpeza, a saída já tem diagnóstico próprio e qualquer outra rejeição Fetch vai para o stderr. `app/core/tests/smoke_feriado_chromium.js:45–56,74–79`

**Validação local**. A análise sintática no V8, a checagem sintática Python, a asserção Python com subprocesso simulado e `git diff --check` passaram. `node --check` e o `unittest` ficaram bloqueados pela ausência de `node` no host. `bin/node_check.sh` requer Docker e varre `app/static`. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/test_smoke_feriado_chromium.py:16–20`, `bin/node_check.sh:33–37`

A exigência de recarga e os dois MORDE permanecem no código. A execução com filho Node real, os controles com Chromium, a certificação pelo Code e pelo opus e a ordem dos eventos nos incidentes de produção seguem [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:70–72,126–133`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:175–192`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:606–620`

## 29/11 18:03 · sessao 069d47b9355b · RAMO2-HERANCA-VAO · construtor · origem=Code

Apliquei exatamente os dois hunks de `pedido.patch` sobre `517fec676`. A comparação com o anexo confirmou **23 adições e 8 remoções**, todas em `MotorBase.calcular_mes`. O diff ficou em dois arquivos. A contagem de `except` nesses arquivos ficou em **18 → 18**. [app/ponto/motor_calculo_v2.py:2562](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2562) · [app/ponto/tests/test_ramo2_heranca_vao.py:155](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:155)

Removi `expectedFailure` dos casos 1, 2, 3 e Espelho e atualizei as docstrings que citavam o aval pendente. As fixtures e as asserções foram preservadas. D passou como controle. Rodei **54 testes sem banco**, todos verdes, com substitutos em memória para Django e ORM. A rodada cobriu herança, composição de fatias, dia local e regra e partição de feriado, incluindo C7. [app/ponto/tests/test_ramo2_heranca_vao.py:36](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:36) · [app/ponto/tests/test_composicao_de_fatias_e_total.py:67](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_composicao_de_fatias_e_total.py:67) · [app/ponto/tests/test_composicao_de_fatias_e_total.py:248](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_composicao_de_fatias_e_total.py:248) · [app/ponto/tests/test_feriado_um_juiz.py:740](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_feriado_um_juiz.py:740) · [app/ponto/tests/test_feriado_um_juiz.py:1092](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_feriado_um_juiz.py:1092) [nao verificado]

### RED-CERTO

Rodei dois mutantes em memória. O primeiro substitui `_juizos = _turnos_na_virada.get(_dia)` por `_juizos = None`. O segundo carrega o blob inteiro do motor da c5, com os testes da c6 ativos. Cada mutante produziu as mesmas **quatro falhas de asserção, com zero erros**. Os valores abaixo são minutos na ordem **competência 11 / competência 12 / janela conjunta**, quando aplicável. [app/ponto/motor_calculo_v2.py:2601](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2601) · [app/ponto/tests/test_ramo2_heranca_vao.py:134](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:134) [nao verificado]

| Caso | Com a regra | Com cada mutante |
|---|---|---|
| 1 · Noturno → diurno | Os dois pares ficam no dia 20. **540 / 0 / 540**. | O juízo isolado da fatia nova também admite o segundo par. **540 / 300 / 840**. [app/ponto/tests/test_ramo2_heranca_vao.py:147](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:147) |
| 2 · Diurno → noturno | Os dois pares ficam no dia 20. **540 / 0 / 540**. | Cada fatia atribui o segundo par à vizinha e o corte descarta os 300 minutos. **240 / 0 / 240**. [app/ponto/tests/test_ramo2_heranca_vao.py:159](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:159) |
| 3 · Volta da pausa | A cauda fica no plantão do dia 20. **660 / 0 / 660**. | A fatia nova conta a cauda de 90 minutos como outro turno. **660 / 90 / 750**. [app/ponto/tests/test_ramo2_heranca_vao.py:163](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:163) |
| Espelho · DNA da véspera | O segundo par herda o dia 20. A consulta do dia 21 na competência 12 devolve **0**. | O segundo par entra no dia 21 com **300**. [app/ponto/tests/test_ramo2_heranca_vao.py:173](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:173) |
| D · Um dia por vínculo | **240 no dia 20 e 240 no dia 21** nos vãos de 0 h, 6 h e 6 h + 1 s, com e sem fatiamento. | D passa com os dois mutantes. Acrescentar `and data_ini <= _vespera < _dia <= data_fim` ao resultado do consenso em `_novo_turno` põe **480 no dia 20** nas fatias de 0 h e 6 h e derruba C7. O controle de 6 h + 1 s passa. [app/ponto/tests/test_ramo2_heranca_vao.py:102](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:102) · [app/ponto/motor_calculo_v2.py:2603](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2603) · [app/ponto/tests/test_feriado_um_juiz.py:1092](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_feriado_um_juiz.py:1092) |

### Escrita e leitura na virada

`apurar_por_fatia` consulta o juiz com a geometria de cada vínculo, guarda as duas respostas por dia em `motor._turnos_na_virada` antes de `calcular_mes` e remove o atributo no `finally`. [app/ponto/services/fechamento.py:370](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:370) · [app/ponto/services/fechamento.py:389](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:389) · [app/ponto/services/fechamento.py:401](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:401)

`MotorBase.calcular_mes` lê o atributo e, no vão de 0 a 6 h na virada, exige que as duas respostas reconheçam os mesmos pares fechados, um na véspera e outro no dia. Com consenso, atribui o dia corrente ao segundo par. Sem consenso, herda o dia anterior. Fora da virada, vale o juízo local. O laço retém `_prev_par` e `_prev_dj` em memória. O dia escolhido governa o corte da fatia e entra em `resultado.dia_da_jornada` por `id(periodo)`. O fechamento mescla esse mapa entre as fatias. [app/ponto/motor_calculo_v2.py:2562](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2562) · [app/ponto/motor_calculo_v2.py:2590](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2590) · [app/ponto/motor_calculo_v2.py:2630](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2630) · [app/ponto/motor_calculo_v2.py:2661](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2661) · [app/ponto/motor_calculo_v2.py:1169](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:1169) · [app/ponto/services/fechamento.py:434](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:434)

- **Espelho** recebe o resultado composto de `autoridade_do_periodo` e o passa a `montar_dias`. [app/ponto/services/espelho.py:1204](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/espelho.py:1204) · [app/ponto/services/espelho.py:1273](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/espelho.py:1273) · [app/ponto/services/espelho.py:1308](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/espelho.py:1308)
- **PDF do Espelho** soma os períodos da sua apuração por fatia e toma as linhas diárias de `espelho_do_colab`. O **PDF do TXT** traduz o conteúdo da exportação gravada. [app/relatorios/pdf_espelho.py:419](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/relatorios/pdf_espelho.py:419) · [app/relatorios/pdf_espelho.py:502](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/relatorios/pdf_espelho.py:502) · [app/relatorios/pdf_espelho.py:596](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/relatorios/pdf_espelho.py:596) · [app/folha/views.py:845](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/folha/views.py:845)
- **TXT Domínio** classifica e monta as linhas com os objetos mensais devolvidos pelo recálculo em modo de leitura. A leitura de competência guardada usa o gravado. [app/folha/views.py:215](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/folha/views.py:215) · [app/folha/views.py:273](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/folha/views.py:273) · [app/ponto/services/fechamento.py:728](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:728)
- **Folha** deriva o `FechamentoMensal` do resultado composto e entrega o mapa à lavratura de `DiaPago`, que agrupa os minutos e as rubricas pelo dia atribuído. A porta de exportação usa o mesmo mapa para comparar o Espelho com o `DiaPago`. [app/ponto/services/fechamento.py:922](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:922) · [app/ponto/services/fechamento.py:1355](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:1355) · [app/ponto/services/dia_pago.py:197](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/dia_pago.py:197) · [app/folha/porta_export.py:106](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/folha/porta_export.py:106)

### Pista

Com Django e banco reais ficam `DuplaContagemDia20Test`, `CaracterizacaoEspelhoTest` e `FeriadoUmJuizPortaTest` **[nao verificado]**. O DIFF da frota em pista e sombra, o zero fora das viradas, a lista das viradas por colaborador, os efeitos em produção e a certificação pelo Code e pelo opus também ficam **[nao verificado]**. [app/ponto/tests/test_dupla_contagem_dia20.py:9](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_dupla_contagem_dia20.py:9) · [app/ponto/tests/test_caracterizacao_espelho.py:16](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_caracterizacao_espelho.py:16) · [app/ponto/tests/test_feriado_um_juiz_porta.py:16](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_feriado_um_juiz_porta.py:16)

## 29/11 17:59 · sessao dd702654517c · FERIADO-L097-MOTOR · construtor · origem=Code

**FERIADO-L097-MOTOR c15 sobre `4d8b5349f`.** No caso 12x36 em memória, com ou sem recusa do sistema revogada, o resultado foi **0 min pagos, 240 min fora da janela, `sem_decisao` e 1 pendente**. A guarda do ciclo permanece no motor. [RED 12x36](ponto/tests/test_feriado_l097_c11.py:260) · [Guarda do motor](ponto/motor_calculo_v2.py:1645)

O espelho usa a lista publicada no resultado composto. A concatenação conserva os registros das fatias e a junção conserva cada ponta, inclusive duas pontas idênticas no mesmo dia. A c15 remove a segunda leitura de `eh_feriado` e dos mapas privados dos motores. [Composição](ponto/services/fechamento.py:354) · [Junção](ponto/services/espelho.py:409) · [Montagem](ponto/services/espelho.py:765)

`detalhe.colabs[].dias[].estado` representa a **decisão vigente na lavratura**. `sem_decisao`, `pendentes` e o `numerador` seguem esse estado porque medem a pendência de decisão. A c15 remove `he_estado_calculo`. Nos C5/C6 de 6x1, a foto após a revogação exige 240 min e 1 pendente. A foto anterior à revogação continua exigindo `nao` e zero pendentes, com a recusa vigente. As checagens de rollback, carimbos e igualdade entre seco e apply foram preservadas. [Estado e contagem](ponto/services/he_pendente_lavrado.py:96) · [Numerador](ponto/services/he_pendente_lavrado.py:236) · [Fotos C5/C6](ponto/tests/test_feriado_um_juiz_porta.py:874) · [Rollback](ponto/tests/test_feriado_um_juiz_porta.py:948) · [Seco e apply](ponto/tests/test_feriado_um_juiz_porta.py:1001) · [Carimbos](ponto/tests/test_feriado_um_juiz_porta.py:1034)

| Campo | Quem escreve e quem lê |
|---|---|
| `dias_sem_previsto_fora_da_janela` e seus `dia`, `hora`, `minutos` | O motor escreve os registros e publica a lista. O fechamento concatena, e `montar_dias` lê cada registro para montar a ponta. [Motor](ponto/motor_calculo_v2.py:1665) · [Publicação](ponto/motor_calculo_v2.py:2920) · [Fechamento](ponto/services/fechamento.py:354) · [Espelho](ponto/services/espelho.py:409) |
| `he_fora_da_janela`, com `hora`, `marco`, `minutos`, `sentido` | `montar_dias` escreve. O retrato lê as pontas e soma os minutos. A tela, o PDF e o portão do TXT também leem essa lista. [Espelho](ponto/services/espelho.py:765) · [Retrato](ponto/services/he_pendente_lavrado.py:96) · [Tela](templates/ponto/espelho.html:189) · [PDF](relatorios/pdf_espelho.py:935) · [Portão](folha/porta_export.py:190) |
| `DecisaoHE.estado`, `detalhe.colabs[].dias[].estado`, `sem_decisao`, `dias`, `pendentes` | A porta escreve `DecisaoHE.estado`. Lote e relavra leem `vigentes()` e alimentam `_linha_do_colaborador`, que escreve `estado` e `sem_decisao`. `_totais_do_retrato` lê as linhas e produz `dias` e `pendentes`. O comando lê os totais. Gestão e Central consultam as vigentes ao exibir a pendência. [Porta](ponto/portas/he.py:65) · [Lote](ponto/services/he_pendente_lavrado.py:215) · [Relavra](ponto/services/he_pendente_lavrado.py:295) · [Totais](ponto/services/he_pendente_lavrado.py:118) · [Comando](ponto/management/commands/lavrar_he_pendente.py:38) · [Gestão](ponto/services/gestao_he.py:302) · [Central](ponto/services/gestao_he.py:497) |
| `detalhe`, `numerador`, `denominador`, `valor` | `lavrar` grava os quatro campos. `ler` devolve `detalhe`. O teste em memória inspeciona o `numerador` entregue ao ORM. Outros leitores dos agregados desta métrica [nao verificado]. [Lavratura](ponto/services/he_pendente_lavrado.py:236) · [Leitura](ponto/services/he_pendente_lavrado.py:311) · [Teste](ponto/tests/test_feriado_l097_c11.py:302) |

**RED → mutante.** Os três REDs deram quatro falhas de asserção na c14, contando os subcasos, e passaram na c15. Os mutantes foram executados em memória. [12x36](ponto/tests/test_feriado_l097_c11.py:260) · [Pontas](ponto/tests/test_feriado_l097_c11.py:279) · [Estado e numerador](ponto/tests/test_feriado_l097_c11.py:302)

- **12x36.** A c14 trocava o estado por `nao` e zerava o contador com a recusa revogada. Tirar `not in CICLOS_FERIADO_SIMPLES` fez o subcaso sem recusa passar a 240 min pagos e 0 fora. [RED](ponto/tests/test_feriado_l097_c11.py:260) · [Guarda](ponto/motor_calculo_v2.py:1647)
- **Pontas.** A c14 chamava `eh_feriado` de novo. Repor essa releitura derrubou o RED. Sobrescrever a ponta anterior do mesmo dia também o derrubou, pela perda de uma das duas pontas. [RED](ponto/tests/test_feriado_l097_c11.py:279) · [Junção](ponto/services/espelho.py:409)
- **Estado e numerador.** Restaurar a precedência de `he_estado_calculo` inverteu os estados e os contadores nos dois subcasos. Gravar todos os dias no numerador também falhou, com `1` onde o esperado era `0`. [RED](ponto/tests/test_feriado_l097_c11.py:302) · [Lavratura](ponto/services/he_pendente_lavrado.py:241)

**Arquivos tocados.** `git diff --check` passou e a comparação por AST contou **0 `except` novos** nos quatro arquivos. [espelho.py](ponto/services/espelho.py:409) · [he_pendente_lavrado.py](ponto/services/he_pendente_lavrado.py:96) · [test_feriado_l097_c11.py](ponto/tests/test_feriado_l097_c11.py:260) · [test_feriado_um_juiz_porta.py](ponto/tests/test_feriado_um_juiz_porta.py:882)

**Sem banco.** Passaram os 9 testes de `test_feriado_l097_c11`, incluindo os REDs da consulta, da recusa envelhecida e do ato do ADMIN. O MORDE O273 de leitores passou por AST. [Testes em memória](ponto/tests/test_feriado_l097_c11.py:154) · [MORDE O273](ponto/tests/test_o273_recusa_do_sistema_envelhece.py:508)

**Para a pista [nao verificado].** O RED de `:601`, os integrados C4/C5/C6, o `NOWAIT` real da O273, a suíte de banco e o DIFF das frotas 10 e 11. Incidência em produção [nao verificado]. A certificação fica com o Code e o opus verificador. [RED :601](ponto/tests/test_feriado_um_juiz_porta.py:601) · [Integrados](ponto/tests/test_feriado_um_juiz_porta.py:719) · [NOWAIT](ponto/tests/test_o273_recusa_do_sistema_envelhece.py:400) · [L-126](docs/LEIS.md:147)

## 29/11 17:58 · sessao bf765330ab20 · RAZAO-DA-SOBRA · verificador · origem=Code

**c10 BLOQUEIA.** A v5 tem um seletor único e o selo E1 continua pegando mudanças na data congelada. O bloqueio está no consumo da razão: o PDF e a tela divergem para dias sem ata, o PDF descarta sobras legadas em atas mistas, e a catraca do coletor deixa passar uma troca de PK por minuto que altera a contagem de turnos abertos. `app/ponto/services/cartorio.py:284` · `app/chamados/tests/test_e1_v6_horizonte.py:36` · `app/ponto/services/espelho.py:708` · `app/relatorios/pdf_espelho.py:563` · `app/ponto/tests/test_razao_sobra_porta_pdf.py:182`

### (a) BLOQUEIA — mesma versão, aplicação diferente

- `versao_para(data, empresa)` resolve a competência com `janela_atual` e escolhe a maior versão aplicável. Com corte 21, conferi em memória `20/09 → 1`, `21/09 e 20/10 → 4`, `21/10 em diante → 5`. Em 29/11, a aberta é 12 e a anterior é 11, inclusive nos extremos do corte efetivo, 2 e 28. A entrada `(5, '2026-11')` é literal. `app/ponto/services/cartorio.py:161` · `app/ponto/services/cartorio.py:265` · `app/ponto/services/cartorio.py:299` · `app/ponto/janelas.py:24` · `app/ponto/janelas.py:60`
- **Derivação paralela.** O cartório usa a mesma versão no hash e na seleção da razão da ata normal. A grade calcula a razão em qualquer competência. Com ata, PDF, tela e supra leem a foto, e a folha/TXT tem seus próprios consumidores da grade lavrada e do mensal. Sem ata, o PDF monta a grade viva e usa `versao_para` para liberar a razão. A tela entrega `orfas_grade=[]`. Assim, uma sobra identificada pela grade em um dia v5 sem ata pode ser explicada no PDF e ficar sem razão na tela. O render do PDF ainda imprime `Desconhecida` quando o coletor deixou `razao_orfa=None` abaixo da v5. `app/ponto/services/cartorio.py:1265` · `app/ponto/services/cartorio.py:1475` · `app/ponto/services/cartorio.py:1496` · `app/escala/utils.py:1036` · `app/relatorios/pdf_espelho.py:546` · `app/relatorios/pdf_espelho.py:567` · `app/relatorios/pdf_espelho.py:871` · `app/ponto/services/espelho.py:708` · `app/ponto/supra_juiz.py:531` · `app/folha/export.py:329` · `app/folha/export.py:388`
- **FILA — guarda do ramo `nunca_bateu`.** Ele usa `versao_para` no hash, mas chama `ata_do_dia` com o default `incluir_razoes=True`. A escrita da chave ainda exige sobra e o ramo exige ausência de batida viva. Uma sobra apurável chegando a esse ramo no fluxo normal fica **[nao verificado]**. `app/ponto/services/cartorio.py:756` · `app/ponto/services/cartorio.py:798` · `app/ponto/services/cartorio.py:1245` · `app/ponto/services/cartorio.py:1276` · `app/ponto/services/cartorio.py:1324` · `app/ponto/services/cartorio.py:1330`

### (b) SEM ACHADO — censo do máximo

- O máximo global do anexo passa de **v4 / 2026-10** para **v5 / 2026-11**. Em produção de código, o máximo executável é `max(aplicaveis)`, que muda de 4 para 5 somente a partir da competência 11. O E1 da base era o leitor que usava o maior horizonte como data do índice. Na c10 ele lê `dict(REGRA_VERSOES)[4]`. A 0053 conserva a expressão “maior horizonte” em comentário histórico. Os pisos X1 e O44 são declarações próprias e conservam, respectivamente, `2026-11` e `2026-09`. `app/ponto/services/cartorio.py:162` · `app/ponto/services/cartorio.py:302` · `app/ponto/services/cartorio.py:306` · `app/ponto/services/cartorio.py:324` · `app/chamados/tests/test_e1_v6_horizonte.py:39` · `app/chamados/migrations/0053_pergunta_unica_por_familia.py:9`
- Nos testes, Isento trocou o máximo global pelo recorte até 10, O219 passou a exigir a tupla completa com v5, e Grade v5 continua usando as três primeiras entradas nas simulações. Grade Folga consulta 08/09. B5-u e X1 chamam o seletor para montar a impressão. Os testes de memória NB e E3 injetam a resposta, e o teste de horizonte da obra extrai a declaração real e cobra a primeira data da 11. O censo da cópia e o diff fornecido deixam **zero leitores executáveis encontrados** ainda amarrando o índice E1 ao maior horizonte da tupla. `app/ponto/tests/test_e3_isento_na_impressao.py:105` · `app/ponto/tests/test_o219_versao_da_regra.py:79` · `app/ponto/tests/test_grade_v5_cartorio_rejulga_a_exportada.py:51` · `app/escala/tests/test_grade_folga_vale_em_toda_competencia.py:70` · `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:128` · `app/ponto/tests/test_x1_folga_sem_adesao.py:146` · `app/ponto/tests/test_e3_nb_impressao_memoria.py:167` · `app/chamados/tests/test_e3_pos_suite_sem_banco.py:147` · `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:58`

### (c) SEM ACHADO — E1 continua mordendo

- A cópia e o diff fornecido mostram **21/09/2026** no modelo, nas duas constraints e na 0053. O `_no_fato` de runtime continua filtrando por `q_do_horizonte`, que lê o atributo da classe. A 0053 usa seu literal no guarda e nas duas condições do índice. No modelo, o hunk altera o comentário. A comparação independente dos blobs da base fica **[nao verificado]**. `app/chamados/models.py:2698` · `app/chamados/models.py:2706` · `app/chamados/models.py:2818` · `app/chamados/models.py:3964` · `app/chamados/models.py:3970` · `app/chamados/migrations/0053_pergunta_unica_por_familia.py:28` · `app/chamados/migrations/0053_pergunta_unica_por_familia.py:55` · `app/chamados/services/fio.py:1746` · `app/chamados/services/fio.py:1770`
- Rodei os dois métodos do selo por extração AST. O controle passou. Mover só o modelo ou só a 0053 para 22/09 derrubou o selo. Mover separadamente a data de cada constraint, mudar o horizonte da v4 para 11 ou restaurar `max(h ...)` também derrubou a asserção correspondente. Índice real, unicidade e backfill com ORM **[nao verificado]**. `app/chamados/tests/test_e1_v6_horizonte.py:36` · `app/chamados/tests/test_e1_v6_horizonte.py:47` · `app/chamados/tests/test_e1_v6_horizonte.py:94` · `app/chamados/tests/test_e1_v6_horizonte.py:121`

### (d) FILA — gravado protegido, leitura e ata podem mudar

- **SEM ACHADO no mensal guardado e no TXT armazenado.** O PDF chama `fechamento_lido` em `somente_leitura=True`. Na 09 guardada com exportação vigente, essa porta lê o mensal gravado e a porta de escrita barra o recálculo. O TXT armazenado é criado pela porta `ExportacaoDominio.registrar`, fora do trajeto da razão. Hashes e igualdade de valores em produção **[nao verificado]**. `app/relatorios/cartao_pela_celula.py:69` · `app/ponto/services/fechamento.py:37` · `app/ponto/services/fechamento.py:659` · `app/ponto/services/fechamento.py:976` · `app/ponto/services/fechamento.py:1688` · `app/ponto/services/fechamento.py:1896` · `app/folha/models.py:174`
- **Sim, há cálculo em leitura e há caminho de relavra de célula na 09.** A grade calcula a razão antes da guarda e o PDF mudou a fonte da marcação histórica. No ensaio em memória de 20/09, a regra ficou em 1: zero carimbos com impressão vencida sem fato novo, um carimbo sem `razoes_orfas` com edição do DNA. `forcar` também atravessa a guarda, e a chamada unitária pode escrever a chave `precedencia` por sua porta depois do julgamento. O impacto no PDF da 09 e a equivalência de dinheiro, causa e retenção com ORM **[nao verificado]**. O controle da obra compara a competência **11**. `app/ponto/services/cartorio.py:1248` · `app/ponto/services/cartorio.py:1501` · `app/ponto/services/cartorio.py:2181` · `app/ponto/portas/celula.py:1242` · `app/relatorios/pdf_espelho.py:563` · `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:41` · `app/ponto/tests/test_razao_sobra_leitores.py:231`

### (e) BLOQUEIA — selo do coletor sem mordida

- **SEM ACHADO em `except`.** No diff fornecido, **0 adicionados e 0 removidos**. E1 preserva as asserções de data, Isento troca a proibição global da v5 pelo recorte até 10, e O219 cobra a tupla completa. Rodei os seis testes sem banco da obra e da porta PDF, todos verdes. `app/ponto/services/cartorio.py:1157` · `app/relatorios/pdf_espelho.py:546` · `app/chamados/tests/test_e1_v6_horizonte.py:44` · `app/ponto/tests/test_e3_isento_na_impressao.py:105` · `app/ponto/tests/test_o219_versao_da_regra.py:79` · `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:25` · `app/ponto/tests/test_razao_sobra_porta_pdf.py:179`
- **Selo sem mordida.** Reproduzi o mutante em memória. Com duas batidas no mesmo minuto, o coletor original marcou uma sobra e manteve um aberto. Projetando só `HH:MM` e `DESCONHECIDA`, marcou as duas e zerou o aberto. A catraca AST passou porque a chamada à porta continuou presente. A cobertura de comportamento com PDF real, o caso da espúria e os tetos SQL **[nao verificado]**. `app/relatorios/pdf_espelho.py:566` · `app/relatorios/pdf_espelho.py:581` · `app/ponto/tests/test_razao_sobra_porta_pdf.py:156` · `app/ponto/tests/test_razao_sobra_leitores.py:134` · `app/relatorios/tests/test_cartao_marca_espuria.py:70` · `app/ponto/tests/test_selo_chokepoint_escrita.py:491`
- **FILA — relógio fora da borda.** O PDF passa `agora` à grade, ao espelho e à sua chamada final de `folha_manda`. O espelho, inclusive quando chamado pelo PDF, chama antes `folha_manda` sem esse instante, deixando o teto cair no relógio ambiente. O cartório unitário consulta `localdate()` e `now()` mesmo quando recebe `agora`. São caminhos preexistentes ainda acessíveis. `app/relatorios/pdf_espelho.py:536` · `app/relatorios/pdf_espelho.py:553` · `app/relatorios/pdf_espelho.py:596` · `app/ponto/services/espelho.py:1330` · `app/relatorios/cartao_pela_celula.py:401` · `app/relatorios/cartao_pela_celula.py:419` · `app/ponto/services/cartorio.py:2140` · `app/ponto/services/cartorio.py:2161`

### (f) BLOQUEIA — escritores, leitores e significado

| Campo ou valor | Quem escreve e quem lê |
|---|---|
| `REGRA_VERSOES`, `regra`, `impressao` | Cartório declara e valida. `versao_para` lê. O cache entrega a versão aos dois hashes e à guarda da ata normal. `carimbar` grava a impressão e os ramos do cartório a comparam. PDF sem ata e placar também consultam a versão. `app/ponto/services/cartorio.py:161` · `app/ponto/services/cartorio.py:273` · `app/ponto/services/cartorio.py:526` · `app/ponto/services/cartorio.py:1160` · `app/ponto/services/cartorio.py:1265` · `app/ponto/services/cartorio.py:1333` · `app/ponto/services/cartorio.py:1486` · `app/ponto/portas/celula.py:1231` · `app/relatorios/pdf_espelho.py:567` |
| `HORIZONTE_DO_FATO` | O módulo do modelo declara, a classe reexporta, e as constraints do modelo leem o literal do módulo. A 0053 declara sua cópia e a usa no guarda e nas constraints. `q_do_horizonte` alimenta `_no_fato`, agrupamento, contadores, dedup e backfill. O backfill também lê a data diretamente para conferir o corte da empresa. `app/chamados/models.py:2706` · `app/chamados/models.py:2818` · `app/chamados/models.py:3964` · `app/chamados/migrations/0053_pergunta_unica_por_familia.py:28` · `app/chamados/migrations/0053_pergunta_unica_por_familia.py:39` · `app/chamados/services/fio.py:1746` · `app/chamados/services/fio.py:2303` · `app/chamados/services/fio.py:2356` · `app/chamados/management/commands/dedup_perguntas_fato.py:79` · `app/chamados/management/commands/backfill_decisoes_pergunta.py:132` · `app/chamados/management/commands/backfill_decisoes_pergunta.py:189` |
| Ocorrências e `ata.razoes_orfas` | `_match_marcos` entrega ocorrências e ocupantes. Os montadores e a reconciliação definem as sobras finais. `_marcar_ausencias` fornece `_saidas_da_parcial`. `_dar_razao_as_sobras` chama `razao_da_sobra`, que escreve `batida_id`, `instante`, `data` da linha, `tipo`, `hora`, `razao` e `escala_nao_descreve`. `ata_do_dia` monta a chave, `lavrar_veredito` atribui e `carimbar` persiste. O censo encontrou um produtor de `ata.razoes_orfas`. `carimbar_precedencia` copia a ata e escreve sua própria chave. `app/escala/utils.py:638` · `app/escala/utils.py:682` · `app/escala/utils.py:1348` · `app/escala/utils.py:2160` · `app/escala/utils.py:1032` · `app/escala/orfa_classe.py:124` · `app/ponto/services/cartorio.py:798` · `app/ponto/services/cartorio.py:1962` · `app/ponto/portas/celula.py:1128` · `app/ponto/portas/celula.py:1238` · `app/ponto/portas/celula.py:1249` |
| Projeção e placar | `sobras_da_ata` lê `razoes_orfas`, `orfas` e `n_orfas`. `grade_da_celula` entrega a projeção à declaração, folha e supra. Espelho, cartão e PDF também leem a porta. O PDF casa por PK, a tela e o supra leem hora e razão, e o placar lê também identidade e instante. Leitura direta de `data`, `tipo` e `escala_nao_descreve` pelos consumidores alterados **[nao verificado]**. `medir_razoes_sobras` produz as contagens, `julgar_colab` acumula e `processar_cartorio` imprime. `app/escala/services/leitor_celula.py:180` · `app/escala/services/leitor_celula.py:186` · `app/escala/services/leitor_celula.py:429` · `app/chamados/services/declaracao_texto.py:104` · `app/folha/export.py:338` · `app/ponto/supra_juiz.py:534` · `app/ponto/services/espelho.py:708` · `app/templates/ponto/espelho.html:249` · `app/relatorios/cartao_pela_celula.py:294` · `app/relatorios/pdf_espelho.py:568` · `app/ponto/services/cartorio.py:804` · `app/ponto/services/cartorio.py:1162` · `app/ponto/management/commands/processar_cartorio.py:71` |

- **BLOQUEIA — campo com dois níveis de identidade.** A porta conserva uma ata mista com PK às `21:15` e sobra legada às `21:16`. Reproduzi que o PDF marca só a primeira, porque qualquer PK na linha desliga o fallback por hora para todas as demais ocorrências. Já numa foto só legada, duas batidas às `21:15` recebem a mesma marca a partir de uma única sobra histórica. `app/escala/services/leitor_celula.py:191` · `app/relatorios/pdf_espelho.py:568`
- **BLOQUEIA — ausência de medida vira razão conclusiva.** `cxr_lavrado` devolve `None` quando a competência do colaborador está sem cobertura. Em memória, `None` e `False` produziram o mesmo `PERIODO_ADICIONAL`. Só o campo auxiliar preservou a diferença, enquanto tela e PDF exibem `razao`. A razão usa a última lavra CxR, que pode mudar sem mudar a impressão da célula. `app/ponto/services/cxr_na_lista.py:152` · `app/ponto/services/cxr_na_lista.py:165` · `app/escala/utils.py:1019` · `app/escala/orfa_classe.py:115` · `app/ponto/services/cartorio.py:498` · `app/templates/ponto/espelho.html:249` · `app/relatorios/pdf_espelho.py:871`
- **FILA — derivação paralela na parcial noturna.** A razão da saída usa o deslocamento real desde a meia-noite da linha. A apuração da parcial converte as sobras pelo `HH:MM`, sem o deslocamento de dia que aplica às células casadas. São dois insumos possíveis para os mesmos juízes de borda quando uma sobra da madrugada fica na linha da véspera. Ocorrência em produção e o caso ORM col306 **[nao verificado]**. `app/escala/orfa_classe.py:73` · `app/escala/utils.py:1336` · `app/ponto/turnos.py:2683` · `app/ponto/turnos.py:2736` · `app/ponto/tests/test_razao_sobra_lavra.py:194`

## 29/11 17:54 · sessao fdc991136fe3 · PISTA3-CHROMIUM-SAI · leitura · origem=Code

## 1. Como o Chromium pode sair com código 0

**Os recortes mostram dois códigos diferentes.** O `0` vem do evento `exit` do processo lançado como Chromium. O `1` é o retorno do Node, reprovado pelo Python antes de conferir o JSON. O Python captura stdout, mas nessa asserção exibe apenas stderr. Assim, o traceback de c9 e c5 é compatível tanto com uma saída antes da medição quanto com uma saída durante a limpeza, depois de o Node receber `pronto` ou até escrever o JSON. A ordem real fica [nao verificado]. Em c11p, o recorte traz a asserção de rc 1 e termina antes da mensagem `Chromium encerrou (0)`, registrada no RELATO. `trechos_fim.txt`, frames `smoke_feriado_chromium.js:39,41` · `trechos.txt:7905–7914,4396–4405` · `app/docs/RELATO.md:16015` · `app/core/tests/smoke_feriado_chromium.js:34–41,128–134` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571–586`

**A cópia permite uma corrida que explica como o `0` do Chromium vira `1` do Node.** Em `exit`, `falha()` rejeita todos os comandos CDP pendentes. A promessa de cada `Fetch.fulfillRequest` ou `Fetch.failRequest` recebe `.catch()` somente quando há `urlRecarga`. Os dois `MORDE` citados fornecem JSON HTMX, ativam `Fetch` e omitem `urlRecarga`. Se houver um Fetch pendente no `exit`, a rejeição pode escapar com a pilha observada, inclusive no `kill()` do próprio lançador. Com apenas um comando aguardado de setup ou navegação pendente, o Node pode escrever JSON com `DevTools: Chromium encerrou (0)`. Se a navegação já respondeu e o Node aguarda `fim`, pode escrever JSON com `Chromium encerrou (0)` como motivo. O comando pendente e a fase dos incidentes ficam [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:34–75,78–97,100–134` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–573,606–620,720–742`

| Caminho | Estado que o dispara e o que a cópia permite |
|---|---|
| **Limpeza do próprio Node** | O único pedido explícito de término no lançador é `navegador.kill()` no `finally`. Ele pode ocorrer após `pronto`, ou antes de a página terminar, se houver erro de CDP, erro na navegação ou expiração do prazo. `encerrando` só fica verdadeiro quando há `urlRecarga`, e `falha()` rejeita os pendentes mesmo quando `encerrando` é verdadeiro. O Chromium ou wrapper responder ao pedido de término saindo com `0` fica [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:34–42,100–134` |
| **Prazo de 30 s, prazo de 120 s ou perda do pai/pipe** | Os 30 s começam depois do setup CDP e resolvem a espera de `fim`. `Page.navigate` tem um `await` separado, então um setup ou uma navegação sem resposta pode levar aos 120 s do `subprocess.run` do Node. Erro de spawn e erro no fd 3 entram em `falha()` por caminhos próprios. Erro síncrono de leitura ou parse também pode interromper o Node. A reação do Chromium a EOF, perda do pai ou fechamento do pipe, inclusive eventual rc 0, fica [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:10–11,34–55,78–97,100–134` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571–574` |
| **Perfil ocupado ou reaproveitado** | Cada `_mede` cria um temporário novo e o Node passa `<temporário>/perfil`. Uma colisão por lock ou instância já existente exigiria reutilização, alias ou substituição do perfil efetivo pelo executável. O caminho normal de duas chamadas simultâneas usa perfis distintos. Se o binário instalado encaminha a chamada a outra instância e retorna `0` nesse estado, e se isso ocorreu na pista, fica [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–573` · `app/core/tests/smoke_feriado_chromium.js:18–23` |
| **Porta ocupada** | DevTools usa pipes privados nos fds 3 e 4. `http://smoke.invalid` é uma origem virtual atendida via `Fetch`; o outro modo usa `file://`. Colisão de porta de DevTools ou do servidor da página exigiria configuração adicional fora desse argv. Flags acrescentadas por wrapper ficam [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:10–23,70–97,108–125` |
| **`/dev/shm`, temporário e concorrência** | O argv inclui `--disable-dev-shm-usage`. O temporário ainda precisa comportar o HTML, os auxiliares e o perfil. Falha ao criar ou preencher o temporário no Python ocorre antes do spawn. Espaço, inodes, quota, permissões, remoção externa, memória, PIDs e CPU podem variar entre workers e jobs. Qual recurso faltou, o uso residual de `/dev/shm` e o mecanismo que terminaria especificamente com `0` ficam [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:545–573` · `app/core/tests/smoke_feriado_chromium.js:18–23` · `bin/suite.sh:561–570` · `bin/recursos.sh:61–81` |
| **Sinal externo, executável ou saída interna do Chromium** | O lançador imprime o nome do sinal se `codigo` vier nulo. Um processo que trate um sinal e saia voluntariamente com `0`, um wrapper que devolva `0` ou o próprio Chromium encerrando internamente passam pelo mesmo `exit` observável. O Python resolve `chromium` e depois `chromium-browser` pelo `PATH`; Python e Node herdam ambiente e diretório de trabalho. Na VM, `suite.sh` repassa TERM/INT/HUP ao filho direto da sua subshell. A entrega ao navegador, o executável efetivo da pista 3 e seu motivo interno de saída ficam [nao verificado]. `app/core/tests/test_smoke_chromium.py:76–77` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:565–573` · `app/core/tests/smoke_feriado_chromium.js:18–23,40–42` · `bin/suite.sh:572–593` |

Os três recortes carimbam a mesma imagem e as mesmas camadas entre si, com três SHAs de código diferentes. D-Bus, VAAPI e avisos de GPU aparecem no stderr de falha. Em sucesso, o Python retém para o juiz apenas linhas `:ERROR:CONSOLE` desse stderr, portanto a comparação exige capturar também tentativas verdes. O RELATO registra ainda a mesma assinatura na pista 2, cujo log bruto fica [nao verificado]. Os runs do meio-dia registram ausência de reprodução e deixam a causa [nao verificado]. `trechos.txt:7914–7935,4405–4426` e carimbos `ROTA PISTA`/`AMBIENTE` dos três recortes · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571–577` · `app/docs/RELATO.md:15614–15615,16234,16262,16266`

## 2. O que subTests, vizinhos e workers compartilham

- **Dentro de um teste**, o `for` chama `_mede` de forma síncrona. Cada subTest recebe seu próprio diretório, `p.html`, cópia de htmx, cópia do popover, JSON quando aplicável, perfil e pipes. Os dois `MORDE` selecionam *um* cenário cada, `base.html / página / feriado / 1366`. O significado histórico de “2/2” como medição interna fica [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:545–574,606–620,720–728,756–769` · `app/core/tests/test_smoke_chromium.py:93–101` · `app/core/tests/smoke_feriado_chromium.js:18–23` · `app/docs/BACKLOG.md:2702`
- **Entre vizinhos**, ausência usa o mesmo lançador, com `smoke-ausencia-*`, `respostas.json`, perfil e pipes próprios, e passa `urlRecarga`. Ambos leem a árvore `app/static` e o mesmo htmx vendorizado. Feriado formulário, excluir feriado, retratar, selo do popover e os consumidores de `abre()` usam temporários próprios e lançam `--dump-dom` sem escolher perfil no argv. O perfil efetivo desses vizinhos fica [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:18,96,152–164` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:33,514` · `app/core/tests/test_smoke_chromium.py:51–52,93–125,164–170` · `app/core/tests/test_smoke_clique_feriado_form.py:70–83` · `app/core/tests/test_smoke_clique_excluir_feriado.py:71–85` · `app/core/tests/test_smoke_retratar_1366.py:95–107,154–165` · `app/core/tests/test_selo_popover_acao.py:155–171`
- **Em `--parallel N`**, a VM faz um `docker run` por suíte. Os workers Django compartilham o ambiente do contêiner, a árvore montada, o sistema de arquivos temporário e o orçamento de recursos. A separação de perfil e pipes continua sendo por tentativa. Para a pista 3, o cliente passa `--parallel` ao SSH somente quando explícito. O N efetivo, a topologia dos contêineres, os mounts e a sobreposição dos três jobs ficam [nao verificado]. `bin/suite.sh:163–176,441–446,561–570` · `bin/recursos.sh:61–81` · `app/core/runner_quarentena.py:41–55,75–96` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–574`

## 3. Medida e RED-CERTO

**Medida proposta por tentativa.** Registrar uma linha do tempo monotônica desde o spawn, com job, pista, SHA, imagem, classe e subTest, worker, PID/PPID de Node e Chromium, executável resolvido e versões, argv efetivo e caminhos reais do temporário e do perfil. Registrar envio e resposta de `Page.navigate`, última `etapa`, chegada de `pronto`, escrita do JSON, motivo que disparou o `finally`, pedido de `kill`, EOF/erro dos pipes, `exit(code, signal)`, `close` e rc ou timeout do Node. No `exit`, tirar um instantâneo dos comandos CDP pendentes com ID, método e idade. Hoje o mapa guarda só os callbacks. Publicar esses dados em diagnóstico fora do stdout JSON, também nas tentativas verdes, sem gravar DOM, corpo HTMX ou ambiente completo. Manter o juiz Python e os critérios de certificação. `app/core/tests/smoke_feriado_chromium.js:26–75,100–134` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571–586` · `app/core/tests/test_ambiente_do_run.py:50–59` · `bin/pista_certifica.sh:41–100`

**Ensaio de separação.** Fixar SHA, imagem, executável e cenário. Confirmar execução dos dois `MORDE` pela telemetria. Comparar pista vazia com jobs concorrentes no mesmo N, depois variar N mantendo a concorrência externa fixa. Correlacionar os eventos com espaço, inodes e mounts de temp e `/dev/shm`, memória/OOM, PIDs, pressão de CPU/I/O e sinais no contêiner e no host. Para D-Bus ou GPU, fazer o mesmo registro nas passagens. Alterar só o fator cuja mudança coincide com a falha reproduzida. Essas medições por tentativa ficam [nao verificado]. `app/docs/PROMPTS.md:3297` · `app/docs/RELATO.md:16234,16262,16266` · `app/core/tests/test_ambiente_do_run.py:50–59`

| Causa a isolar | Cura restrita e prova proposta |
|---|---|
| **Fetch pendente durante a limpeza** | Observar toda promessa de `responde()`, marcar a intenção de encerramento em ambos os consumidores antes do `kill()` e conservar o veredito já aceito. **RED:** um filho CDP controlado responde à navegação, envia `pronto`, deixa um Fetch pendente e sai `0` ao receber o pedido de término. Exigir rc 0 do Node e um único JSON intacto. O mutante que volta a instalar `.catch()` só com `urlRecarga` deve reabrir a rejeição. Um segundo teste faz o filho sair `0` **antes** de `pronto` e exige falha do instrumento. Ele mata o mutante que aceita qualquer saída `0`. Preservar o teste de ausência que exige a recarga. REDs propostos, execução [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:34–75,100–134` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:579–586,764–769` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:161–192` |
| **CDP ou pipe travado, erro de entrada, timeout** | Cobrir a fase comprovadamente travada com prazo e motivo próprios, incluindo setup e navegação se forem o gargalo. Tratar fim do pipe ou erro de leitura no ponto em que ocorrer e recolher o filho com prazo limitado. **RED:** filho controlado segura apenas `Page.navigate`, fecha apenas o fd 4 ou força erro de leitura do recurso, conforme a causa reproduzida. Exigir o motivo e a etapa específicos. O mutante remove o prazo ou o tratamento da fase correspondente. Execução [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:34–55,78–97,100–134` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571–575` |
| **Perfil, porta ou wrapper** | Se a medição mostrar perfil efetivo comum, corrigir quem o reutiliza. Se mostrar wrapper que muda flags ou mascara o status, corrigir esse wrapper ou selecionar o executável comprovado. **RED:** duas chamadas simultâneas pelo caminho real reproduzem o conflito e devem completar com perfis distintos e CDP por pipe. O mutante fixa um perfil comum ou restaura a sobrescrita comprovada. A cópia já passa perfil distinto e pipe no argv. RED dessa causa hoje [nao verificado]. `app/core/tests/test_smoke_chromium.py:76–77` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–573` · `app/core/tests/smoke_feriado_chromium.js:18–23` |
| **Temp, `/dev/shm`, pressão ou interferência externa** | Corrigir só o recurso ou agente medido. Para temp, ajustar o mount, quota, permissão ou limpeza que falhou. Para `/dev/shm`, ajustar a montagem apenas se houver uso comprovado. Para OOM, PIDs ou CPU, ajustar o limite afetado ou limitar apenas a concorrência dos navegadores. Para sinal externo, corrigir o emissor ou seu alvo. Para D-Bus/GPU, corrigir a dependência específica se o ensaio demonstrar causalidade. **RED:** reproduzir sob a condição medida e exigir `pronto` e o veredito correto após a cura. O mutante restaura somente a condição que causou a falha. Causa e RED atual [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:18–23,34–42,100–134` · `bin/recursos.sh:61–81` · `bin/suite.sh:561–593` · `trechos.txt:7914–7935,4405–4426` |

Os controles de produto são os dois `MORDE` existentes. Remover o `summary` deve produzir `Gatilho ausente no calendário`. Lançar a exceção simulada deve produzir `Exceção na sonda: falha simulada ao medir o gatilho`. Uma saída do navegador antes da medição deve reprovar ambos como falha do instrumento. A linha da obra também prevê retirar a pista 3 do pouso por linha própria. Pela porta `suite.sh`, a inteira de pouso já segue pela VM, como cobra o selo; o guia ainda indica pista 3. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:305–311,327–328,502–506,606–620,764–769` · `app/docs/BACKLOG.md:2702` · `bin/suite.sh:501–507,561–570` · `bin/tests/test_suite_rota_pista.sh:223–226` · `app/docs/MODO-CHAT-CODEX.md:53–57`

## 4. Quem escreve e quem lê

| Recurso | Escritor e leitor |
|---|---|
| **`smoke-feriado-*/` e `perfil/`** | Python cria e limpa o pai. Node calcula e passa o caminho do perfil. O Chromium é o consumidor e escritor esperado do perfil; arquivos internos, dono efetivo e outros limpadores ficam [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–574` · `app/core/tests/smoke_feriado_chromium.js:18–23,131–134` |
| **`p.html`, `htmx.js`, `static`, `popover-acao-smoke.js`** | `renderiza` grava `p.html`, copia o htmx vendorizado e cria o link `static` para `app/static` nessa classe. `_serve_popover_js` lê `p.html` e `app/static/js/popover-acao.js`, grava a cópia local e reescreve a referência no HTML. Node lê e serve os arquivos no modo virtual. Chromium lê diretamente no modo `file://`. `app/core/tests/test_smoke_chromium.py:51–52,93–101` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:33,514,545–564` · `app/core/tests/smoke_feriado_chromium.js:78–97,108–124` |
| **`respostas-htmx.json`, fragmentos e rotas** | Python prepara calendário, painel e ficha pelo `Client` Django. Escreve o JSON opcional, lido pelo Node antes do spawn, e incorpora os fragmentos no HTML. No drawer a sonda serve os fragmentos em memória. A rota `ponto:feriado_vira_trabalho` é lida como `action` do formulário e o botão é medido por geometria. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:124–126,244–252,352–364,421–429,567–570,631–646,735–763` · `app/core/tests/smoke_feriado_chromium.js:10–13,78–97` · `app/ponto/urls.py:59` |
| **Portas, sockets e pipes** | Node escreve comandos no fd 3 e Chromium lê. Chromium escreve respostas e eventos no fd 4 e Node lê. A página escreve no binding `smokeRegistra`. O smoke usa origem virtual ou arquivo, com zero listeners TCP próprios. No lado Django, ORM e sessão escrevem no banco de teste e views leem pelo PostgreSQL CI, `DB_PORT` padrão `5432`. Os recortes mostram Chromium tentando acessar `/run/dbus/system_bus_socket`; o provedor desse socket e os demais arquivos de runtime ficam [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:18–23,41–75,78–97,108–125` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:129–133,502–506,517–543,631–644` · `app/config/settings/base.py:143` · `app/config/settings/ci.py:6–18` · `trechos.txt:7914–7918,4405–4409` |
| **Executáveis, saída e certificação** | O Dockerfile instala Node, Chromium e fontes. Python localiza Chromium por `PATH`, executa o script Node e captura seus fluxos. Node encaminha stderr do Chromium e escreve o JSON em stdout; Python lê rc, medidas e console. A suíte escreve `AMBIENTE`, `suite.sh` lê e republica log e recibo remotos e o certificador lê os arquivos fornecidos. A configuração efetiva do lançador remoto e o escritor do recibo na pista 3 ficam [nao verificado]. `app/Dockerfile:8,28–35` · `app/core/tests/test_smoke_chromium.py:76–77` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–586` · `app/core/tests/smoke_feriado_chromium.js:23–24,128–134` · `app/core/tests/test_ambiente_do_run.py:43–59` · `bin/suite.sh:459–499` · `bin/pista_certifica.sh:13–29` |

## 29/11 17:53 · sessao 865a33529680 · SUITE-POR-IMPACTO · leitura · origem=Code

# SUITE-POR-IMPACTO · Dossiê antes do construtor [nao verificado]

**A E3 v10 pousou segundo o RELATO.** O merge foi `90f3fa66b`, da candidata `1ee368261`. O deploy saiu com `rc 0`, e o push posterior registrou `origin/main=4b75cba10`. O complemento E3-RESTO-R3 c17 pousou em `f8ee770a5`. A GRADE ainda mostra a E3-FORMA-SQL em voo. Para o pré-requisito do BACKLOG, o registro de pouso é `90f3fa66b`. A ancestralidade até `c8fe9d364` fica [nao verificado], pois a cópia veio sem `.git`. `app/docs/BACKLOG.md:1176` · `app/docs/RELATO.md:3978` · `app/docs/RELATO.md:3961` · `app/docs/RELATO.md:3959` · `app/docs/RELATO.md:845` · `app/docs/GRADE-MESTRA.md:585` · `CLAUDE.md:381`

A obra é **MÃO DUPLA**, com Codex na parte aberta e opus na LISTA FECHADA. Usei a seção 2 de `r.md` como anexo da 1700 e conferi o censo no código. O marcador da cópia ainda aponta para `ORDEM-VIVA-2911-1030`. Os textos integrais dos avais 1700 e 1730, o dossiê em `logs/` e a confirmação Git do hash da cópia ficam [nao verificado]. A conferência desta entrega foi somente leitura. `CLAUDE.md:381` · `CLAUDE.md:389` · `CLAUDE.md:467` · `app/docs/BACKLOG.md:8` · `.gitignore:53` · `r.md`, seção 2 do anexo

## 1. Mapa

- **Hoje, `--volta <base>` é seleção por referências.** `vizinhos_da_volta.py` lê `git diff <base> HEAD -- app`, exclui `app/docs/` e inclui testes tocados que ainda existem, módulos que citam arquivos tocados por AST ou regex, o app da migration tocada e os selos globais. Entrega labels no stdout e motivos no stderr. Dependências transitivas, imports dinâmicos, views via URL, signals, templates indiretos e consumidores de migrations de outro app estão fora do alcance declarado. `bin/vizinhos_da_volta.py:4` · `bin/vizinhos_da_volta.py:25` · `bin/vizinhos_da_volta.py:64` · `bin/vizinhos_da_volta.py:92` · `bin/vizinhos_da_volta.py:116`
- **`suite.sh` decide a execução.** Converte as labels em `--only`, filtra pela lista da régua e valida o formato. Helper com falha ou lista vazia sai `rc 1`. A guarda reconhece uma seleção que cubra a descoberta inteira e exige `pre-opus <OBRA>` ou `pouso <OBRA>`. Com `--dir`, o recorte efetivo e a inteira `pre-opus` podem ir à pista3. A inteira `pouso` segue pela VM. `bin/suite.sh:195` · `bin/suite.sh:200` · `bin/suite.sh:223` · `bin/suite.sh:273` · `bin/suite.sh:292` · `bin/suite.sh:379` · `bin/suite.sh:501`
- **Falta ligar a cobertura dinâmica à porta.** O contrato pede que a suíte noturna produza o mapa teste→arquivo por contexto de execução, com geração na pista3 para o PRONTO-5(a). A decisão compara o **SHA do mapa com a árvore candidata** e inclui os testes que executaram os arquivos mudados, os testes novos ou alterados, os selos de host e os contratos AST. Pedem inteira as mudanças em template, migration, settings, fixture, conftest ou `bin/`, a criação, remoção ou renomeação de `.py` de produção e mapa com **mais de 24 h**. A dependência `coverage==7.15.0` já está declarada. `app/docs/BACKLOG.md:1176` · `app/docs/PROMPTS.md:1682` · `app/docs/PROMPTS.md:1683` · `app/docs/PROMPTS.md:1686` · `app/requirements.txt:12`
- **Onde o mapa mora.** O histórico aponta `logs/suite_impacto/` e as gerações de replay em `logs/suite_impacto/pronto5/`. O mapa do pai `270f75b7` ficou sem promoção após sete falhas nos dois módulos Chromium. O mapa anterior, `e54eae6e`, tinha 124,6 h e devolveu `INTEIRA` em `--so-decidir`. Caminho do artefato ativo, formato e mecanismo de publicação ficam [nao verificado]. Para a primeira volta, proponho publicar sob `logs/suite_impacto/` um mapa completo por SHA, com instante de geração, e usar o instante para decidir a idade. `app/docs/RELATO.md:5929` · `app/docs/RELATO.md:5931` · `app/docs/RELATO.md:5943` · `.gitignore:53`

## 2. Censo de escritores e leitores

| Caminho | Quem chama, lê ou escreve | JUIZ-FECHADA |
|---|---|---|
| `bin/suite.sh` | A sessão e `volta_intermediaria.sh` chamam. Lê `regua.sh::LABELS`, chama `vizinhos_da_volta.py` e escreve os motivos no caminho indicado por `VOLTA_PORQUE` ou em temporário. Encaminha à pista ou à trava local. `app/docs/RELATO.md:13751` · `bin/volta_intermediaria.sh:33` · `bin/suite.sh:195` · `bin/suite.sh:205` · `bin/suite.sh:501` · `bin/suite.sh:562` | **Comum.** Nomeia `pre-push.sh`, `codex_pergunta.sh` e `pista_certifica.sh` em comentários. `bin/suite.sh:17` · `bin/suite.sh:44` · `bin/suite.sh:324` |
| `bin/vizinhos_da_volta.py` | `suite.sh` chama. Lê Git, arquivos de teste e `selos_globais_da_volta.txt`. Escreve labels e justificativas nos dois fluxos da chamada. `bin/suite.sh:206` · `bin/vizinhos_da_volta.py:25` · `bin/vizinhos_da_volta.py:116` | **Comum.** `bin/codex_pergunta.sh:280` · `bin/codex_pergunta.sh:283` |
| `bin/regua.sh::LABELS` | Fonte canônica. A própria régua usa a lista, roda pela trava e escreve `.regua_stamp`. Leitores diretos incluem `suite.sh`, `pre-push.sh` e `pista_certifica.sh`. `bin/regua.sh:23` · `bin/regua.sh:165` · `bin/regua.sh:196` · `bin/suite.sh:195` · `bin/pre-push.sh:184` · `bin/pista_certifica.sh:67` | **Comum.** A régua chama `hooks.sh check` e nomeia `pre-push.sh`. `bin/regua.sh:130` |
| `bin/pre-push.sh` | O hook instalado por `hooks.sh` delega a ele. Lê o SHA do push, executa o selo LEI-AKITA, materializa a árvore e confere o carimbo da régua. Com carimbo válido para a árvore e o commit, pula o arsenal de negócio. O control-plane `tenants` segue pela chamada própria. `bin/hooks.sh:67` · `bin/pre-push.sh:33` · `bin/pre-push.sh:65` · `bin/pre-push.sh:142` · `bin/pre-push.sh:184` · `bin/pre-push.sh:198` | **Fechado nominal.** `bin/codex_pergunta.sh:280` |
| `bin/tests/test_suite_rota_pista.sh` | Exercita a `suite.sh` real em árvore temporária com dublês de régua, vizinhos, trava, Docker e SSH. No caso `--volta`, exige as labels no pedido remoto e zero chamadas à trava local. Como o helper é dublê, esse caso prova a rota. `bin/tests/test_suite_rota_pista.sh:27` · `bin/tests/test_suite_rota_pista.sh:137` · `bin/tests/test_suite_rota_pista.sh:215` | **Selo fechado.** Nomeia `pista_certifica.sh` no comentário do recibo. `bin/tests/test_suite_rota_pista.sh:79` · `bin/codex_pergunta.sh:285` |
| `bin/volta_intermediaria.sh` | A sessão ou o agente chama. Lê o diff para Ruff, chama `test_disjuntor.sh` e `suite.sh --volta`, agrega o veredito e escreve `.log`, `.disjuntor.log`, `.porque` e `.fim`. `app/docs/RELATO.md:13751` · `bin/volta_intermediaria.sh:7` · `bin/volta_intermediaria.sh:19` · `bin/volta_intermediaria.sh:29` · `bin/volta_intermediaria.sh:48` | **Comum.** Nomeia `disjuntor` no texto. O selo vizinho `test_volta_intermediaria_rc.sh` é fechado pelo mesmo nome, que o juiz reconhece sem `.py`. `bin/volta_intermediaria.sh:4` · `bin/tests/test_volta_intermediaria_rc.sh:4` · `bin/codex_pergunta.sh:281` |

Também leem `LABELS` `regua_relogio.sh`, `regua_calendario.sh`, `vigia_arvore.sh` e `molde_autocura/rodar.sh`. O selo `test_labels_fonte_unica.sh` é fechado por nomear `pre-push.sh` e `hooks.sh`. O juiz vale para o texto da cópia **ou** da base, inclusive comentário. `bin/regua_relogio.sh:27` · `bin/regua_calendario.sh:22` · `bin/vigia_arvore.sh:75` · `bin/molde_autocura/rodar.sh:25` · `bin/tests/test_labels_fonte_unica.sh:49` · `bin/tests/test_labels_fonte_unica.sh:58` · `bin/codex_pergunta.sh:276` · `bin/codex_pergunta.sh:330`

## 3. Pré-requisitos e delta recuperado

- **Calendário e E3 têm pouso registrado.** Calendário `8c23399a`, E3 v10 `90f3fa66b`. O `JUIZES.md` identifica a E3 de leitores pela projeção `porta_da_tarefa`, que a cópia usa em Folha e Vigia. O pouso anterior `e70a54f7e` era da fase X1, com 1 de 10 itens de E3-LEITORES. `app/docs/RELATO.md:6781` · `app/docs/RELATO.md:3978` · `app/docs/RELATO.md:4810` · `app/docs/JUIZES.md:88` · `app/folha/fora_da_folha.py:80` · `app/chamados/services/vigia_fio.py:635`
- **O que vale recuperar.** `7cd053ac` é o rebase histórico de quatro commits sobre `4d5fd8df`, com sete selos de host verdes registrados. `2d91d5905` é a referência recuperada no BACKLOG e também carrega o PRONTO-6 de `OTIMIZA-1`, com escrita proposta em `logs/suites.log` e leitura no ESTADO. Vale recuperar o seletor, a geração e as provas aplicáveis. O PRONTO-6 tem fila própria depois desta obra. O verde antigo certifica a execução registrada naquela base. `app/docs/BACKLOG.md:1176` · `app/docs/RELATO.md:5943` · `app/docs/RELATO.md:5939` · `app/docs/BACKLOG.md:2650`
- **O que precisa de reconciliação.** O desenho antigo envolve `suite.sh`, régua, certificado e `pre-push.sh`. A cópia já tem `--volta`, guarda de motivo, proteção da árvore durante a espera e rota pista3/VM. São cruzamentos de comportamento e de responsabilidade. `git log`, `git diff --stat 2d91d5905 HEAD` e `git diff --stat 7cd053ac HEAD` falharam por falta de `.git` ou dos objetos. Lista de arquivos do delta, estatísticas e conflitos de merge ficam [nao verificado]. `app/docs/PROMPTS.md:1683` · `app/docs/RELATO.md:6744` · `bin/suite.sh:140` · `bin/suite.sh:200` · `bin/suite.sh:292` · `bin/suite.sh:501` · `CLAUDE.md:381`

## 4. Divisão da escrita

**Codex construtor:** seletor e gerador em `bin/` comum, integração na decisão de `bin/suite.sh`, eventual ajuste em `vizinhos_da_volta.py` e na passagem de argumentos de `volta_intermediaria.sh`, selo novo de seleção e fallback com texto conferido pelo juiz. A régua é comum, e `LABELS` segue como fonte única. A árvore descartável recebe as regressões para a prova. O diff de entrega fica em `bin/`. `CLAUDE.md:389` · `bin/codex_pergunta.sh:283` · `bin/regua.sh:23` · `app/docs/BACKLOG.md:1176` · `r.md`, seção 2 do anexo

**Opus:** qualquer alteração em `pre-push.sh`, `pista_certifica.sh`, `test_suite_rota_pista.sh` ou outro selo que o juiz classifique como fechado. Isso inclui o selo de rc da volta e o de fonte única de labels se precisarem mudar. Codex pode rodar os selos existentes na volta autorizada e entregar o rascunho do delta fechado. O merge que toca `bin/` exige `APROVA-DIFF <OBRA> guardado=<sha256>` do opus. `bin/codex_pergunta.sh:280` · `bin/tests/test_suite_rota_pista.sh:79` · `bin/tests/test_volta_intermediaria_rc.sh:4` · `bin/tests/test_labels_fonte_unica.sh:49` · `CLAUDE.md:389` · `CLAUDE.md:394` · `r.md`, seção 2 do anexo

## 5. RED PRONTO-5(a)

O RELATO registra **cinco falhas em três módulos** em `7a8e4604`, com 28 testes verdes no HEAD de referência. O recorte de 202 módulos deixou os três de fora. A falha comum foi cobrança com veto vigente. A volta `13963efb` voltou a consultar o veto e deixou os cinco verdes. Os cinco IDs históricos do log ficam [nao verificado]. Estes são os cinco casos de replay reconstruídos pelos testes da cópia. `app/docs/RELATO.md:6852` · `app/docs/RELATO.md:6917` · `app/docs/RELATO.md:6918`

| Caso de replay | Resultado esperado |
|---|---|
| 1. Cartório julga furo parcial com escala corroborada como errada | Zero cobranças, `emitidos=0`, `vetados=1`. `app/ponto/tests/test_cartorio_veto_nao_e_emitido.py:76` |
| 2. Julgamento na hora encontra furo na volta do intervalo com veto de régua | Zero cobranças. `app/ponto/tests/test_furo_parcial_sem_cobranca.py:198` |
| 3. O termômetro derruba o veto | Zero cobranças durante o veto. Depois da queda, rejulga e nasce uma cobrança. `app/ponto/tests/test_veto_que_cai_rejulga.py:92` |
| 4. Segunda passada com o mesmo veto e os mesmos insumos | A célula é pulada na segunda passada. `app/ponto/tests/test_veto_que_cai_rejulga.py:109` |
| 5. A supervisão desfaz a corroboração | Zero cobranças antes do ato. A retirada do veto rejulga na hora, emite uma vez e deixa uma cobrança. `app/ponto/tests/test_veto_que_cai_rejulga.py:144` |

A seleção precisa conter `ponto.tests.test_cartorio_veto_nao_e_emitido`, `ponto.tests.test_furo_parcial_sem_cobranca` e `ponto.tests.test_veto_que_cai_rejulga`. Gere o mapa no main limpo do dia e injete a regressão em outra árvore. Use como referência o caminho c2 e a guarda de nascimento atual para reproduzir o escape até os cinco REDs pelo motivo certo. **Mutante do seletor:** retire a ligação arquivo→módulo que justifica a entrada de um dos três, num cenário em que o módulo só entre por essa ligação. O selo deve apontar a label perdida e falhar por asserção. Replay e mutante executados ficam [nao verificado]. `app/docs/BACKLOG.md:1176` · `app/docs/RELATO.md:6917` · `app/chamados/reconciliador.py:1018` · `app/chamados/models.py:1192` · `CLAUDE.md:387` · `r.md`, seção 2 do anexo

## 6. Perguntas de lei

0. **Abre? Sim para a parte aberta quando chegar a vaga de instrumento da Ordem A.** E3 e Calendário têm registro de pouso. PRONTO-5(a) está decidido. A primeira ação na fila do anexo é medir `PISTA3-CHROMIUM-SAI`. A medição registrada às 12:32 ficou verde sob carga e a causa da falha segue [nao verificado]. A abertura efetiva da vaga da 1700 fica [nao verificado]. `app/docs/BACKLOG.md:1176` · `app/docs/RELATO.md:3978` · `app/docs/RELATO.md:6781` · `app/docs/RELATO.md:15404` · `app/docs/RELATO.md:16266` · `r.md`, seção 2 do anexo
1. **Qual motivo autoriza a inteira no meio da obra quando o mapa vence ou o diff exige inteira?** A regra de impacto manda inteira, e a porta atual só aceita `pre-opus <OBRA>` e `pouso <OBRA>`. O chamador intermediário atual passa `--volta` sem motivo. Falta confirmar se a sessão antecipa `pre-opus` ou se haverá motivo próprio por corte. A primeira volta pode provar a decisão de inteira e a recusa da porta sem motivo enquanto essa resposta estiver pendente. `app/docs/BACKLOG.md:1176` · `bin/suite.sh:273` · `bin/suite.sh:292` · `bin/volta_intermediaria.sh:33`
2. **Qual recibo poderá alimentar o “JÁ VERDE” do push?** O aval antigo prevê aproveitar a inteira paralela certificada. A porta vigente mantém a inteira de pouso na VM, e o hook confere carimbo, árvore e commit. A integração do recibo fica para o opus com a regra vigente explicitada. `app/docs/PROMPTS.md:1683` · `bin/suite.sh:501` · `bin/pre-push.sh:65` · `bin/codex_pergunta.sh:280`

### Brief da 1ª volta · pronto para colar

> **OBRA SUITE-POR-IMPACTO · Codex construtor · MÃO DUPLA · PRONTO-5(a).** Na vaga da Ordem A, parta do main do dia e registre o SHA. Compare `2d91d5905` e `7cd053ac` com `git diff --stat` e lista de caminhos. Traga o delta aplicável da seleção e preserve a guarda de motivo, a conferência de árvore, a rota vigente e a fonte única de labels. Entregue a parte aberta em `bin/` comum. Passe ao opus eventual rascunho de `pre-push.sh`, certificação ou selo fechado. `app/docs/BACKLOG.md:1176` · `app/docs/RELATO.md:5943` · `bin/suite.sh:140` · `bin/suite.sh:195` · `bin/suite.sh:292` · `bin/suite.sh:501` · `bin/codex_pergunta.sh:280`
>
> **Feche o contrato de cinco linhas no RELATO antes de construir.** `CLAUDE.md:471`
>
> 1. Quem chama — a suíte noturna na pista3 gera o mapa por contexto de coverage, e `suite.sh --volta` consome o mapa na volta intermediária. `app/docs/BACKLOG.md:1176` · `bin/volta_intermediaria.sh:33`
> 2. Quem espera — a sessão recebe seleção ou motivo de inteira, labels justificadas e o veredito da volta. `bin/suite.sh:205` · `bin/volta_intermediaria.sh:32` · `bin/volta_intermediaria.sh:48`
> 3. Falha e limite — gere mapa completo com SHA e instante, compare SHA do mapa com árvore candidata e prove `INTEIRA` para mapa >24 h e para as classes previstas. Proposta para mapa ausente, inválido ou sem base comparável: pedir inteira com motivo explícito. Aplique a resposta à pergunta 1 para autorizar a execução. `app/docs/BACKLOG.md:1176` · `app/docs/PROMPTS.md:1683` · `app/docs/PROMPTS.md:1686` · `bin/suite.sh:292`
> 4. Medida — entregue tempo de geração, idade do mapa, universo e percentual selecionado, os cinco REDs pelo motivo, o GREEN na base limpa e o mutante de ligação morto pelo selo. Rode os selos de host e contratos AST. Exclusão de smoke do mapa só com falha por carga demonstrada e linha própria. `app/docs/PROMPTS.md:1682` · `app/docs/PROMPTS.md:1683` · `app/docs/PROMPTS.md:3227` · `app/docs/RELATO.md:6917`
> 5. Quem desliga — registre no contrato o corte do Ronald e o retorno à porta vigente. `app/docs/RELATO.md:13755` · `CLAUDE.md:471`
>
> Mapa no main limpo, reinjeção só na árvore de replay. Exija os três módulos e os cinco REDs, com o mutante acusando qual ligação sumiu. Inclua o caso de teste novo com `.py` de produção alterado e prove os fallbacks de idade e classe. A sessão confere o motivo do RED e o mutante antes de gravar. Proibido `except` novo, laço sem teto, tocar prod, misturar pouso de produto, construir DIFF-POR-IMPACTO ou GATE-PELA-CLASSE nesta volta. Entregue SHA, arquivos, mapa, replay e laudo RED/GREEN. Opus final e inteira em paralelo no mesmo hash, inteira de pouso pela VM e recibo do diff guardado para o merge. `app/docs/BACKLOG.md:1176` · `app/docs/PROMPTS.md:1686` · `app/docs/RELATO.md:6852` · `CLAUDE.md:387` · `CLAUDE.md:394` · `bin/suite.sh:501` · `r.md`, seção 2 do anexo

## 29/11 17:53 · sessao 4a6f8115e8f5 · CUSTO-DE-COORDENACAO · construtor · origem=Code

Apliquei somente a sobra F4 do vocabulário sobre o `main` local em `c8fe9d364`. Os dois trechos do anexo encaixaram sem conflito. Mantive o corpo do varredor do anexo e desdobrei seu teste em dois casos, com cobertura explícita de `.py`, `.html` e `.md`. O diff do selo de host entre `main` e `df24302c5` estava vazio. [Varredor e lista](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/pautas/tests/test_contract_vocabulario.py:29) · [Casos F4](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/pautas/tests/test_contract_vocabulario.py:66) · [Selo de host](/home/ronald/wt-codex-custo-de-coordenacao-174840/bin/tests/test_relato_guarda_pedido_de_patch.sh:49)

```text
git diff --stat c8fe9d364
 app/pautas/tests/test_contract_vocabulario.py | 76 ++++++++++++++++++++-------
 1 file changed, 58 insertions(+), 18 deletions(-)
```

**`except` de 1 → 1**, conferido por AST. O `except (UnicodeDecodeError, OSError)` foi movido para `_ruins(raiz)` com o mesmo corpo `continue`. [test_contract_vocabulario.py:49](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/pautas/tests/test_contract_vocabulario.py:49)

**Testes sem banco.** `manage.py test pautas.tests.test_contract_vocabulario --settings=config.settings_test --verbosity 2` parou antes da coleta com `ModuleNotFoundError: No module named 'django.core'`. Executei em memória com `unittest.TestCase`, usando o varredor real: **3 passaram**, o P1 da árvore e os dois casos F4. A execução com `SimpleTestCase` e o teste de metadados de `Pauta` ficam **[nao verificado]**. [manage.py:11](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/manage.py:11) · [P1](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/pautas/tests/test_contract_vocabulario.py:61) · [Teste de `Pauta`](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/pautas/tests/test_contract_vocabulario.py:89) [nao verificado]

| Mutante executado em memória | RED observado |
|---|---|
| **m1** remove `or rel in DIARIOS_DE_MAQUINA`, restaurando a condição da base | `test_diarios_de_maquina_ficam_fora_da_varredura` falha em `assertEqual(_ruins(tmp), [])`. A lista contém uma ocorrência de cada um dos três diários. Remover cada caminho da lista individualmente também derrubou o teste. [Asserção](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/pautas/tests/test_contract_vocabulario.py:73) | [nao verificado]
| **m2** troca `in` por `not in` na condição de descarte, fazendo o varredor ler só os diários | `test_MORDE_palavra_vetada_em_fontes_do_produto` recebe `[]` em `assertEqual(achados, ['docs/OUTRO.md', 'x/mod.py', 'x/tela.html'])`. O teste dos diários também falha, pois os três passam a ser lidos. [Asserção do produto](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/pautas/tests/test_contract_vocabulario.py:87) · [Asserção dos diários](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/pautas/tests/test_contract_vocabulario.py:73) | [nao verificado]

| Diário | Quem escreve | Quem lê |
|---|---|---|
| `RELATO.md` | A sessão registra os marcos. O vigia grava alarmes, `gerar_cortes.py` atualiza a tabela de cortes e `deploy_agendado.sh` registra seus eventos. [CLAUDE.md:516](/home/ronald/wt-codex-custo-de-coordenacao-174840/CLAUDE.md:516) · [esteira_vigia.py:895](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/core/esteira_vigia.py:895) · [gerar_cortes.py:136](/home/ronald/wt-codex-custo-de-coordenacao-174840/bin/gerar_cortes.py:136) · [deploy_agendado.sh:44](/home/ronald/wt-codex-custo-de-coordenacao-174840/bin/deploy_agendado.sh:44) | O gerador do handoff, o Stop e o disjuntor leem o topo. `rc_sem_colher.py` lê as marcas de colheita e `relato.sh` encaminha o arquivo para publicação raspada. [handoff_sessao.sh:106](/home/ronald/wt-codex-custo-de-coordenacao-174840/bin/handoff_sessao.sh:106) · [hook_stop_fila1.py:521](/home/ronald/wt-codex-custo-de-coordenacao-174840/bin/hook_stop_fila1.py:521) · [disjuntor.py:787](/home/ronald/wt-codex-custo-de-coordenacao-174840/bin/disjuntor.py:787) · [rc_sem_colher.py:102](/home/ronald/wt-codex-custo-de-coordenacao-174840/bin/rc_sem_colher.py:102) · [relato.sh:130](/home/ronald/wt-codex-custo-de-coordenacao-174840/bin/relato.sh:130) | [nao verificado]
| `RELATO-ARQUIVO.md` | A sessão move para lá os blocos com mais de três dias, pela DIETA. [CLAUDE.md:519](/home/ronald/wt-codex-custo-de-coordenacao-174840/CLAUDE.md:519) · [RELATO-ARQUIVO.md:3](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/docs/RELATO-ARQUIVO.md:3) | A sessão consulta o histórico, com busca registrada em `DOSSIES.md`. O censo Esmeril também registra ocorrências no arquivo. Leitor operacional recorrente **[nao verificado]**. [DOSSIES.md:158](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/docs/DOSSIES.md:158) · [esmeril_celula_censo_de_hoje.txt:30](/home/ronald/wt-codex-custo-de-coordenacao-174840/bin/esmeril_celula_censo_de_hoje.txt:30) |
| `HANDOFF-SESSAO.md` | `handoff_sessao.sh` gera e grava a saída. [handoff_sessao.sh:346](/home/ronald/wt-codex-custo-de-coordenacao-174840/bin/handoff_sessao.sh:346) | Os hooks `SessionStart` de `compact` e `clear` leem o conteúdo. O Stop consulta o `mtime`. [.claude/settings.json:40](/home/ronald/wt-codex-custo-de-coordenacao-174840/.claude/settings.json:40) · [.claude/settings.json:53](/home/ronald/wt-codex-custo-de-coordenacao-174840/.claude/settings.json:53) · [hook_stop_fila1.py:1133](/home/ronald/wt-codex-custo-de-coordenacao-174840/bin/hook_stop_fila1.py:1133) |

**Fora da lista**, `FABRICANTE.md` registra uma linha por corrida do fabricante. A escrita automática recorrente desse arquivo fica **[nao verificado]**. `RELATO-CHAMADO-EM-RAIA.md` é o diário da raia e `HANDOFF_SESSAO.md`, com sublinhado, é uma passagem de sessão em prosa. [FABRICANTE.md:1](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/docs/FABRICANTE.md:1) · [RELATO-CHAMADO-EM-RAIA.md:3](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/docs/RELATO-CHAMADO-EM-RAIA.md:3) · [HANDOFF_SESSAO.md:3](/home/ronald/wt-codex-custo-de-coordenacao-174840/app/docs/HANDOFF_SESSAO.md:3)

Main vivo fora da cópia, produção e certificação pelo Code e pelo opus **[nao verificado]**.

_9302 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
