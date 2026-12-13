# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 15:51** · publicado em **13/12/2026 15:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 15:51 · sessao 5a8a8e3ce694 · PUBLICADOR-NUMA-PASSADA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: fazer o selo reprovar uma segunda varredura real | onde: bin/tests/test_nome_numa_varredura.sh:109

**BLOQUEIA**

- O teto conta chamadas aos padrões instrumentados. Injetei uma segunda varredura completa das corridas em `mascarar` e `achados`, e o teste passou nas duas operações. `bin/tests/test_nome_numa_varredura.sh:20`, `bin/tests/test_nome_numa_varredura.sh:99`

**FILA**

- Um CPF com dígitos Unicode pode ficar exposto no diagnóstico de recusa após a troca de um token. Reproduzido também com o laço antigo. `bin/nome_no_texto.py:191`, `bin/nome_no_texto.py:222`, `bin/raspar_publico.py:36`
- `apos_id` conta um casamento mesmo quando o texto fica intacto. `bin/nome_no_texto.py:181`, `bin/nome_no_texto.py:191`

**Verificado**

- Em 36.072 comparações sintéticas com o laço antigo do diff, texto, contadores e ordem dos achados coincidiram, inclusive com sobreposição, repassada e Unicode. Nenhum caso mascarou a mais ou a menos. Na etapa de tokens, 400 mil caracteres e um token deram 4,3 ms no antigo e 45,9 ms no novo. `bin/nome_no_texto.py:56`, `bin/nome_no_texto.py:146`, `bin/nome_no_texto.py:169`
- Chaves e assinaturas preservadas. O Codex, o relato e o estado do Codex chegam pelo raspador. O teste da Grade reordena `tok_solto`. `bin/nome_no_texto.py:69`, `bin/nome_no_texto.py:169`, `bin/nome_no_texto.py:197`, `bin/codex_pergunta.sh:883`, `bin/relato.sh:226`, `bin/codex_estado.sh:30`, `bin/tests/test_grade_publicada.py:343`
- Selo novo passou. As mutações em memória caíram por borda, perda de consulta, exceção, caixa e Unicode. Os patches originais, o selo público integral e a igualdade de bytes e ordem em produção ficam [nao verificado]. `bin/tests/test_nome_numa_varredura.sh:42`, `bin/tests/test_publicacao_sem_nome.sh:32`, `x_equivalencia_real.txt:17`

## 13/12 15:51 · sessao 5e624be82892 · - · - · origem=Ronald (tmux)

- `CLAUDE.md:11-23,123-140` e `app/docs/LEIS.md:59-60,76,88` determinam fonte única: exibição lê marcações cruas, apuração lê `batidas_apuraveis`, PDF e espelho leem o mesmo juiz de dia. `app/docs/CORTES.md:344` determina o dia do turno que reclama a PK e o dia local quando nenhum turno a reclama. L-085 rege o dia de início da jornada (`app/docs/LEIS.md:119`). Presença apurável consome só marcas vivas (`app/docs/CORTES.md:673`).
- A autoridade de estado é `Batida.retratada_em`, separada de `aprovada` (`app/ponto/models.py:65-70`). A leitura crua já existe em `app/ponto/turnos.py:3126-3146`, por PK, preservando dias das vivas e reapresentando marcas retratadas só em memória. `timestamp` e `tipo` vêm do registro (`app/ponto/models.py:25-27`). Mesmo minuto pode conter duas PKs com segundos distintos (`app/ponto/models.py:105-109`, `app/ponto/turnos.py:3036-3053`).
- `app/docs/CORTES.md:341-342` estabelece motivo obrigatório pela porta humana, trilha e desfazer em 7 dias, além de limitar o ícone de decisão humana a ato humano. `app/ponto/services/retratar_humano.py:76-98,146-178,187-206` lê motivo por PK e grava/desfaz pela porta. `app/ponto/services/retratar_humano.py:11-12` registra riscado em tela e asterisco em documento. O calendário chama marca automática de “DECISAO HUMANA” quando inexiste `b.decisao` (`app/templates/colaboradores/partials/_calendario_grade.html:138`). A lacuna é a exposição do motivo por audiência. Exemplo de texto livre de uma retratação: (a) status comum e detalhes onde já autorizados, (b) propagação também do motivo cadastrado a colaborador/PDF, com revisão de contrato. [não verificado]
- Na virada, calendário usa data local da retratada (`app/colaboradores/services/calendario.py:373-378`) e o PDF auditável usa reapresentação em memória (`app/relatorios/pdf_espelho.py:259-261`, `app/ponto/turnos.py:3132-3145,3194-3199,3229-3240`). Se E às 22h e S retratada às 02h, a regra de projeção pode usar (a) juiz vigente em reapresentação só de leitura, S em D se reclamada, ou (b) dia civil D+1 para qualquer retratada, pois a marca saiu dos turnos vivos. `app/docs/CORTES.md:344` manda obedecer ao juiz mas não explicita o universo reapresentado, e L-085 rege a jornada. [não verificado]
- `CLAUDE.md:158-174` e `app/docs/CORTES.md:646` classificam diff em `ponto/` como mão única, com censo, mutante, revisão e opus. `CLAUDE.md:233-238` exige alcance em pessoas e dias na entrada de obra, com limiar de 10 e condição de dinheiro errado exportado. A divergência de software sustenta a classe **OBRA**; abertura formal pelo critério quantitativo da sonda fica [não verificado]. `CLAUDE.md:189-202,218-221` e `app/docs/LEIS.md:140` exigem duas opções com custo para lacuna real.
- `.claude/skills/cura-e-selos/SKILL.md:13-19,25-27` exige contrato, RED, censo e semântica comum. `.claude/skills/fila-e-dossie/SKILL.md:32-34` exige dossiê e matriz. `.claude/skills/front-ui/SKILL.md:14-16` disciplina as duas cascas. `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-36`, `app/docs/CORTES.md:671`, `app/docs/LEIS.md:127,160-161` distinguem projeção online e competência guardada ou não guardada. Nenhuma regeneração decorre do contrato de exibição.
- Padrão principal literal `single source of truth / um juiz por pergunta` (`app/docs/PLANO-PADROES.md:55-58`). `Immutable event log + compensating event` / `batida so retratada` é a invariante preservada (`app/docs/GLOSSARIO.md:28`). `app/docs/LEIS.md:146` exige que o padrão declarado seja realizado. Os testes existentes de transição/isolamento estão em `app/ponto/tests/test_porta_retratar_batida.py:94,132,201,223` e `app/ponto/tests/test_batidas_apuraveis.py:32,46`.

## 13/12 15:47 · sessao 3878e5894d96 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: Code repetir a comparação byte a byte e certificar os selos | onde: bin/tests/test_mapa_juizes.sh:63

O único valor alterado no registro foi o motivo de `o par e relampago?`. A comparação por AST confirmou que chaves, perguntas, sítios, assinaturas e predicados foram preservados. O mapa foi regravado integralmente com os bytes do gerador. [app/core/juizes.py:1239, bin/gerar_mapa_juizes.py:66]

### RED observado e mutantes

- **Base gravada.** O selo de host saiu com `rc=1` e apontou apenas a ausência de `ponto/juiz_dia_aberto.py::dia_aberto_descontada_a_sobra`. Depois da regeneração, saiu com `rc=0`, `FAMS=6 REFS=78`. [app/core/juizes.py:221, bin/tests/test_mapa_juizes.sh:45, bin/tests/test_mapa_juizes.sh:63]
- **Base regenerada em memória.** A guarda `GuardasDoEmbutidoTest.test_MORDE_textos_descrevem_a_lavra_do_cron` passou com o Markdown antigo gravado e falhou na projeção da base, na asserção de `lavra C13`. Com o motivo corrigido, passou também na projeção regenerada. Executei o método existente com `unittest.TestCase` no lugar de `django.test.SimpleTestCase`. [app/ponto/tests/test_guardas_par_relampago.py:9, app/ponto/tests/test_guardas_par_relampago.py:34]
- **`01.patch`.** O patch devolve o texto antigo do motivo ao registro. Apliquei o conteúdo do patch em memória e regenerei o Markdown em memória antes de executar a mesma guarda. A única linha da projeção que mudou foi a do par relâmpago, e a guarda matou o mutante com `AssertionError: 'lavra C13' not found`. [bin/mutantes_m1_mapa/01.patch:5, app/docs/MAPA-JUIZES.md:27, app/ponto/tests/test_guardas_par_relampago.py:39]
- **`mapa_cron_retrata`.** O mutante existente encontrou uma única ocorrência da frase longa no mapa corrigido. A substituição por `decide e RETRATA` também fez a guarda falhar na asserção de `lavra C13`. [app/ponto/tests/par_relampago_mutantes.py:367, app/ponto/tests/par_relampago_mutantes.py:424, app/ponto/tests/test_guardas_par_relampago.py:39]

### Censo do motivo

- **Produção.** O gerador lê o valor e o publica. O RELATO encaminha o mapa à raspagem, que lê o documento inteiro e o compara com os padrões de dados pessoais. Nenhum leitor de produção encontrado compara a redação específica do motivo com um valor esperado. O diagrama usa as chaves e a contagem de `SEM_JUIZ`. [bin/gerar_mapa_juizes.py:48, bin/relato.sh:226, bin/relato.sh:234, bin/raspar_publico.py:28, bin/nome_no_texto.py:134, app/core/management/commands/gerar_diagrama.py:753, app/core/management/commands/gerar_diagrama.py:782]
- **Testes.** O contrato de batida exige que o motivo esteja preenchido. A guarda lê a linha do Markdown e exige `lavra C13` e `tripwire_celulas`. O mutador procura a frase longa e exige uma ocorrência. O selo de publicação varre o documento inteiro em busca de dados pessoais. O selo de mapa lê o Markdown para conferir famílias, referências de juízes e a marca de geração. [app/ponto/tests/test_contract_juiz_batida.py:204, app/ponto/tests/test_guardas_par_relampago.py:37, app/ponto/tests/par_relampago_mutantes.py:368, app/ponto/tests/par_relampago_mutantes.py:424, bin/tests/test_publicacao_sem_nome.sh:60, bin/tests/test_mapa_juizes.sh:24, bin/tests/test_mapa_juizes.sh:42, bin/tests/test_mapa_juizes.sh:61]

### Diff do mapa

| Mudança | Linha no mapa | Fonte no registro |
|---|---|---|
| Motivo do par relâmpago passa a conter `lavra C13 em competencia aberta e relata a exportada para a Pauta DP` | `app/docs/MAPA-JUIZES.md:27` | `app/core/juizes.py:1239` |
| Entra `dia_aberto_descontada_a_sobra` | `app/docs/MAPA-JUIZES.md:36` | `app/core/juizes.py:221` |
| Entra `razao_da_sobra` | `app/docs/MAPA-JUIZES.md:70` | `app/core/juizes.py:1342` |
| A pergunta de `pode_executar_csf` vira “a cobranca sem furo pode ser executada pelo sistema?” e muda de posição pela ordenação | `app/docs/MAPA-JUIZES.md:102`, `bin/gerar_mapa_juizes.py:44` | `app/core/juizes.py:318` |
| Entra `destino_volta` | `app/docs/MAPA-JUIZES.md:166` | `app/core/juizes.py:748`, `app/core/juizes.py:764` |
| Pendentes de `tela` passam de 109 para 108 | `app/docs/MAPA-JUIZES.md:177` | `app/core/juizes.py:770` |
| Pendentes de `portas` passam de 124 para 123 | `app/docs/MAPA-JUIZES.md:185` | `app/core/juizes.py:1073` |
| Total de juízes de `turno/marcos` passa de 15 para 16 | `app/docs/MAPA-JUIZES.md:192` | `app/core/juizes.py:221` |
| Total de juízes de `escala` passa de 2 para 3 | `app/docs/MAPA-JUIZES.md:194` | `app/core/juizes.py:1342` |
| Totais de `tela` passam de 11 para 12 juízes e de 109 para 108 pendentes | `app/docs/MAPA-JUIZES.md:199` | `app/core/juizes.py:764`, `app/core/juizes.py:770` |
| Total de pendentes de `portas` passa de 124 para 123 | `app/docs/MAPA-JUIZES.md:200` | `app/core/juizes.py:1073` |
| Total geral passa de 100 para 103 juízes e de 244 para 242 pendentes, com 5 sem juiz | `app/docs/MAPA-JUIZES.md:201`, `bin/gerar_mapa_juizes.py:62` | `app/core/juizes.py:221`, `app/core/juizes.py:764`, `app/core/juizes.py:770`, `app/core/juizes.py:1073`, `app/core/juizes.py:1342` |

### Reprodução byte a byte

Execute a partir de `app/`. O comando abaixo captura a saída do gerador em memória e a compara com o mapa gravado. Para regravar, acrescente `--gravar` depois de `python3 -`. [bin/gerar_mapa_juizes.py:15, bin/gerar_mapa_juizes.py:66]

```bash
PYTHONDONTWRITEBYTECODE=1 python3 - <<'PY'
from io import StringIO
from pathlib import Path
import sys

gerador = Path("../bin/gerar_mapa_juizes.py")
mapa = Path("docs/MAPA-JUIZES.md")
saida = StringIO(newline="\n")

def abrir(caminho, modo, *, encoding):
    assert (caminho, modo, encoding) == ("/app/docs/MAPA-JUIZES.md", "w", "utf-8")
    return saida

exec(compile(gerador.read_bytes(), str(gerador), "exec"), {"open": abrir})
dados = saida.getvalue().encode("utf-8")
if sys.argv[1:] == ["--gravar"]:
    mapa.write_bytes(dados)
else:
    assert mapa.read_bytes() == dados, "MAPA-JUIZES.md difere da projeção"
PY
```

Execução pelo runner Django, suíte completa, publicação e certificação pelo Code e pelo Opus [nao verificado]. [nao verificado]

## 13/12 15:44 · sessao b536d1e8b29a · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: certificação do Code e verificação do Opus | onde: bin/tests/test_inventario_gerador.sh:6

Migrei as 65 etiquetas para `caminho.py::nome_qualificado` ou `caminho.md#chave`. Nas quatro baterias, só o campo `nascente` mudou. CMP-16 aponta para `_dias_sem_decisao` e AUS-06 para a pergunta sobre o recibo de férias. [app/ponto/tests/test_inventario_escala.py:191, app/ponto/tests/test_inventario_ausencia.py:148, app/folha/tests/test_inventario_folha.py:134, app/folha/tests/test_inventario_competencia.py:475]

Gerador e censo chamam o mesmo resolvedor. Ambos recusam âncoras ausentes, ambíguas e no formato antigo. O guia publica a linha atual em `arquivo:linha`. Os testes conferiram a retenção da emissão anterior, o manifesto e o reuso. [app/folha/tests/_inventario_bateria.py:90, app/folha/tests/_inventario_c3_mutantes.py:132, bin/gerar_inventario.py:265, bin/gerar_inventario.py:277, bin/gerar_inventario.py:698, bin/tests/test_grade_fonte_em_dados.py:927]

**RED observado.** Na base, reproduzi 25 falhas nos 21 testes do selo, 24 por CMP-16 e uma por AUS-06. Os dois testes de publicação, rodados à parte, também pararam em CMP-16. Para observar o RED específico dos cinco testes novos, ajustei em memória os ponteiros numéricos de CMP-16, AUS-06 e ESC-09. Assim, os cinco falharam pelas regras que exercitam. Na cópia final passaram os 21 testes originais, os cinco novos e os dois de publicação. [app/folha/tests/test_inventario_competencia.py:475, app/ponto/tests/test_inventario_ausencia.py:148, app/ponto/tests/test_inventario_escala.py:354, bin/tests/test_grade_fonte_em_dados.py:883, bin/tests/test_grade_publicada.py:806, bin/tests/test_inventario_gerador.sh:6]

| Mutante | Motivo da morte observada |
|---|---|
| `bin/mutantes_m1_ancora/01.patch:8` | Aceita a primeira ocorrência de uma âncora duplicada. Gerador e censo aceitaram a duplicata em Python e em Markdown. `bin/tests/test_grade_fonte_em_dados.py:961` |
| `bin/mutantes_m1_ancora/02.patch:9` | Devolve a linha 1 quando a âncora some. Gerador e censo aceitaram a remoção nas duas fontes. `bin/tests/test_grade_fonte_em_dados.py:950` |
| `bin/mutantes_m1_ancora/03.patch:19` | Fixa a primeira linha resolvida. A função e a chave da tabela mantiveram as linhas antigas após a inserção. `bin/tests/test_grade_fonte_em_dados.py:900` |
| `bin/mutantes_m1_ancora/04.patch:58` | Faz o censo usar uma cópia do resolvedor. O teste detectou que o censo deixou de chamar o resolvedor da bateria. `bin/tests/test_grade_fonte_em_dados.py:883` |
| `bin/mutantes_m1_ancora/05.patch:8` | Volta a aceitar `caminho:linha`. Gerador e censo aceitaram a etiqueta numérica de CMP-16. `bin/tests/test_grade_fonte_em_dados.py:976` |

**[nao verificado]** Suíte Django com banco, emissão em produção, certificação do Code e verificação do Opus. [nao verificado]

## 13/12 15:43 · sessao 9c2fcd670ae6 · ORIGEM-DISPUTA-S84-RETRO · verificador · origem=Code

RESUMO: achado | proximo: rodar a suíte inteira e conferir o grafo com a 0079 da Folha | onde: app/ponto/migrations/0079_alter_batida_origem_s84.py:7

**BLOQUEIO.** Nenhuma regressão da candidata isolada foi demonstrada. O recorte registra 12 testes verdes. A integração com a `0079` da Folha tem uma condição de bloqueio: se as duas migrations ficarem como folhas independentes de `ponto`, o Django recusa o grafo. A obra introduz essa colisão potencial ao adicionar sua própria folha. O arquivo e a dependência da outra `0079` ficam [nao verificado]. `x_red.txt:2` · `x_red.txt:28` · `app/ponto/migrations/0079_alter_batida_origem_s84.py:7` · `app/docs/RELATO.md:1388` · `app/docs/RELATO.md:4783`

**FILA.** Já na main, o espelho web omitia a procedência, alguns painéis exibiam a chave crua, o tooltip recebia entidades HTML e o PDF cortava a observação. A obra melhora o rótulo onde a procedência já aparece. A repetição no ramo sem carimbo e o detalhe do corte estão na seção 5. `app/templates/ponto/espelho.html:77` · `app/templates/ponto/espelho.html:254` · `app/templates/core/dashboard2.html:287` · `app/templates/core/_origem_batida.html:14` · `app/relatorios/pdf_espelho.py:658`

### 1. D1 a D5

- **D1 — Cumprida.** A chave `disputa_s84_retro` recebe **Marcação retroativa de disputa (S84)** nas choices usadas pelo campo. `app/ponto/models.py:16` · `app/ponto/models.py:23` · `app/ponto/models.py:49`
- **D2 — Cumprida.** O serviço lê o rótulo do modelo e preserva a saída para valores desconhecidos. A frase usa esse rótulo nos três ramos de vínculo. `app/ponto/services/procedencia_batida.py:28` · `app/ponto/services/procedencia_batida.py:75`
- **D3 — Cumprida na cópia.** A `0079` depende da `0078_ausencia_agendamento_ferias` e contém um único `AlterField`, sem operação de dados. `app/ponto/migrations/0079_alter_batida_origem_s84.py:6` · `app/ponto/migrations/0079_alter_batida_origem_s84.py:10`
- **D4 — Cumprida.** O plantio passa e grava a chave literal. A guarda por prefixo, a lista de intocáveis e a classificação de aparelho preservam o tratamento da S84. `app/chamados/services/materializacao.py:1704` · `app/ponto/registro_batida.py:224` · `app/ponto/management/commands/detectar_par_relampago.py:114` · `app/ponto/services/veredito_celula.py:20` · `app/ponto/registro_batida.py:101`
- **D5 — Cumprida no diff fornecido.** São os quatro arquivos autorizados. A migration altera somente a declaração do campo. A cópia veio sem metadados Git, então confirmei o conteúdo local e usei o diff anexado para delimitar os arquivos. A identidade Git do hash e o estado gravado em produção ficam [nao verificado]. `app/ponto/models.py:23` · `app/ponto/services/procedencia_batida.py:28` · `app/ponto/migrations/0079_alter_batida_origem_s84.py:11` · `app/ponto/tests/test_procedencia_batida.py:42`

### 2. Quem escreve e quem lê

- **Escrita.** O ramo `hora` do materializador fornece `disputa_s84_retro`, a porta `registrar_batida` grava o argumento e o materializador liga a pergunta e registra a trilha. O ramo `data_hora` fornece `disputa_ancora`. As portas API/PWA, a regularização externa e o veredito também passam origens à mesma porta. Há ainda uma reclassificação de batida existente: a aprovação offline chama `anotar` com `origem='app'`. O comando de ensaio usa `semear` para escrita em lote. `app/chamados/services/materializacao.py:1703` · `app/chamados/services/materializacao.py:1760` · `app/chamados/services/materializacao.py:1779` · `app/chamados/services/materializacao.py:1824` · `app/ponto/registro_batida.py:223` · `app/api/views.py:660` · `app/api/views_core.py:649` · `app/ponto/services/triagem_batida.py:699` · `app/chamados/services/regularizacao_ext.py:67` · `app/ponto/services/veredito_celula.py:490` · `app/ponto/views.py:483` · `app/ponto/registro_batida.py:365` · `app/ponto/registro_batida.py:473`
- **Leitores que mudam.** O campo passa a aceitar a chave, `get_origem_display()` ganha o rótulo e o filtro do Admin oferece `?origem__exact=disputa_s84_retro`. O Admin usa `origem` na coluna e no filtro e é de leitura. A procedência é o leitor explícito de `Batida.ORIGEM_CHOICES` em produção que encontrei. A renderização integral do Admin fica [nao verificado]. `app/ponto/models.py:49` · `app/ponto/tests/test_procedencia_batida.py:44` · `app/ponto/tests/test_procedencia_batida.py:61` · `app/ponto/admin.py:11` · `app/core/admin.py:53` · `app/ponto/services/procedencia_batida.py:31`
- **Seleção e regras.** Auditoria, passivo e vigia consultam a chave literal. O par-relâmpago consulta o prefixo. Veredito e flip consultam os intocáveis. A procedência exclui `app`; selfie, cron de selfie, adesão e fila offline têm seus próprios filtros. Esses caminhos usam o valor gravado. `app/chamados/management/commands/auditar_disputas.py:103` · `app/ponto/services/passivo_s84.py:53` · `app/ponto/management/commands/vigia_plantio_overnight.py:30` · `app/ponto/management/commands/vigia_plantio_overnight.py:73` · `app/ponto/management/commands/detectar_par_relampago.py:114` · `app/ponto/services/veredito_celula.py:420` · `app/ponto/services/flip_auto.py:238` · `app/ponto/services/procedencia_batida.py:42` · `app/ponto/registro_batida.py:116` · `app/ponto/management/commands/marcar_foto_ausente_retro.py:68` · `app/colaboradores/services/senha_provisoria.py:24` · `app/ponto/views.py:452`
- **API, templates e JavaScript.** Espelho v2 e diagnóstico diário devolvem a chave crua. O diagnóstico também alimenta a ficha e a mensageria. Os dois `api_me` selecionam `origem` internamente e devolvem a contagem de batidas. Modal do painel e histórico, tabela e mapa do colaborador exibem o valor cru. As cores e os ícones desses caminhos vêm do tipo, do estado da linha ou da presença de procedência. A apresentação no app nativo e a existência de consumidores externos que validem a enumeração ficam [nao verificado]. `app/api/views.py:1441` · `app/ponto/services/dia_do_colab.py:61` · `app/colaboradores/services/ficha.py:282` · `mensageria/nucleo/core_client.py:352` · `app/api/views.py:304` · `app/api/views.py:363` · `app/api/views_core.py:290` · `app/api/views_core.py:349` · `app/core/views.py:980` · `app/core/views.py:1005` · `app/templates/core/dashboard2.html:269` · `app/templates/core/dashboard2.html:287` · `app/templates/colaboradores/detalhe.html:184` · `app/templates/colaboradores/detalhe.html:237` · `app/templates/core/_origem_batida.html:14`
- **SQL, importação, agregação e exportação.** O SQL da conferência incremental inclui `origem` no hash dos dados crus. O AEJ web devolve `410` e aponta para sincronização Nexti externa, cujo código fica [nao verificado]. Nos caminhos examinados, a API monta os dicionários diretamente, o contador de `/me/` conta linhas, o TXT consulta apuração e vigência, e o PDF é o exportador que consome o rótulo. Há ainda cópia crua na simulação, no diagnóstico de slots, na trilha do passivo e na nota do detector de ausências. `bin/sombra_incremental.sh:34` · `bin/sombra_incremental.sh:76` · `app/ponto/views.py:58` · `app/api/views.py:1436` · `app/api/views.py:363` · `app/folha/export.py:668` · `app/folha/export.py:1033` · `app/relatorios/pdf_espelho.py:650` · `app/ponto/services/simular_dia.py:32` · `app/chamados/management/commands/medir_ramo_slot_celula.py:141` · `app/ponto/management/commands/passivo_disputa_retro.py:168` · `app/ponto/management/commands/detectar_ausencias.py:879`

### 3. `NAO_DECLARADOS` e texto antigo

O teste retirado da main exigia que a S84 estivesse no mapa auxiliar, fora das choices e com rótulo humano. As duas primeiras condições foram revogadas pelo brief. A terceira tem cobertura no display, na procedência e no teste de que valor desconhecido continua visível. O teste de `chamados` ainda injeta `NAO_DECLARADOS={}` no ambiente local, mas verifica texto de **Ajuste Manual** e a trilha de validação/materialização. Essa sobra já existia na main e fica em **FILA**. `x_diff_obra.txt` [nao verificado quanto à linha do anexo] · `app/ponto/tests/test_procedencia_batida.py:50` · `app/ponto/tests/test_procedencia_batida.py:75` · `app/ponto/tests/test_procedencia_batida.py:92` · `app/ponto/tests/test_procedencia_batida.py:173` · `app/chamados/tests/test_e4c_f8_sem_banco.py:125`

A busca pelo rótulo antigo não encontrou comparação literal ativa na cópia. Tela e PDF consomem a frase montada. O comentário do calendário guarda a formulação histórica, e o backlog ainda descreve a chave como fora das choices. É **FILA** de documentação que já vinha da main. `app/templates/core/_origem_batida.html:14` · `app/ponto/services/procedencia_batida.py:99` · `app/colaboradores/services/calendario.py:738` · `app/docs/BACKLOG.md:1864`

### 4. Migration, SQL e trava

A definição anterior e a nova mantêm `CharField`, `max_length=20` e `default='app'`. A diferença é a choice. A previsão para o PostgreSQL é **nenhum DDL ou DML sobre `ponto_batida` e nenhuma trava de tabela nela por essa operação**. A aplicação ainda registra a migration em `django_migrations`. O SQL emitido e as travas observadas ficam [nao verificado]. `app/ponto/migrations/0031_alter_batida_origem.py:16` · `app/ponto/migrations/0079_alter_batida_origem_s84.py:11` · `app/requirements.txt:13`

O recorte verde inclui a igualdade entre o campo da migration e o do modelo. Isso verifica o campo alvo. O resultado de `makemigrations --check --dry-run` para a árvore inteira fica [nao verificado]. O Python disponível não importa `django.core.management`. Na integração, o grafo precisa terminar com uma única folha de `ponto`; o teste também fixa o nome e a dependência atuais e precisa acompanhar eventual encadeamento. `app/manage.py:9` · `app/ponto/tests/test_procedencia_batida.py:95` · `x_red.txt:2` · `x_red.txt:28`

### 5. O que aparece na tela e no PDF

| Superfície | Antes e depois |
|---|---|
| **Espelho web do colaborador e do gestor** | Com ou sem pergunta, as listas mostram hora e tipo sem a frase de procedência. Já era assim na main, embora o montador anexe a frase. `app/ponto/views.py:119` · `app/ponto/views.py:211` · `app/templates/ponto/espelho.html:77` · `app/templates/ponto/espelho.html:155` · `app/templates/ponto/espelho.html:254` · `app/ponto/services/espelho.py:761` |
| **Calendário do DP/gestor** | Onde o ícone aparece, **“plantada por resposta de disputa (passivo S84)”** vira **“Marcação retroativa de disputa (S84)”**. Com pergunta, segue a data/autor da validação, o carimbo de materialização disponível ou o número da pergunta e o aviso de falta de carimbo. Sem pergunta, segue “Sem pergunta de origem registrada” e a indicação do histórico. Para órfã sem permissão de veredito, a linha mostra a razão da sobra sem o ícone de procedência. `app/colaboradores/views.py:2030` · `app/templates/colaboradores/partials/_calendario_grade.html:136` · `app/templates/core/_origem_batida.html:14` · `app/ponto/services/procedencia_batida.py:52` · `app/ponto/services/procedencia_batida.py:75` |
| **PDF auditável e informacional** | Ambos usam o mesmo renderizador. Nas observações sai a hora seguida da mesma procedência, com o rótulo novo e o complemento correspondente à presença da pergunta. O limite é de **120 caracteres para todas as observações do dia**. O rótulo novo libera dez caracteres. No ensaio em memória com uma única nota e pergunta sem carimbo, a candidata termina em “ainda sem”, antes de dizer o que falta. A renderização do PDF e a incidência real desse corte ficam [nao verificado]. `app/relatorios/pdf_espelho.py:650` · `app/relatorios/pdf_espelho.py:658` · `app/relatorios/pdf_espelho.py:748` · `app/relatorios/pdf_espelho.py:800` · `app/ponto/services/procedencia_batida.py:81` |

**FILA de texto já presente na main.** O ramo sem carimbo repete “disputa”. O `title` recebe sequências como `&oacute;` via interpolação comum, e o conversor do PDF apaga `&aacute;` em “está”, produzindo “est” quando o trecho cabe. O rótulo novo melhora o caso sem pergunta ao retirar a atribuição direta a uma resposta. `app/ponto/services/procedencia_batida.py:75` · `app/ponto/services/procedencia_batida.py:81` · `app/ponto/services/procedencia_batida.py:85` · `app/ponto/services/procedencia_batida.py:99` · `app/templates/core/_origem_batida.html:14`

### 6. REDs, mutantes e cobertura retirada

| Prova | Resultado |
|---|---|
| **Campo, display e filtro** | Na main, o campo dá erro e os outros dois subtestes falham. M1 repete os três sinais esperados ao retirar a choice, além de quebrar a paridade com a migration e o rótulo da procedência. A classe exata da exceção do campo fica [nao verificado]. `app/ponto/tests/test_procedencia_batida.py:44` · `x_red.txt:4` · `x_red.txt:11` |
| **Procedência com e sem pergunta** | A main e M2 falham nos dois subtestes do rótulo e na prova que troca a choice em memória. M2 também derruba o teste anterior que exige o modelo como fonte. `app/ponto/tests/test_procedencia_batida.py:63` · `app/ponto/tests/test_procedencia_batida.py:90` · `app/ponto/tests/test_procedencia_batida.py:168` · `x_red.txt:8` · `x_red.txt:18` |
| **Migration** | Na main, falta o módulo pedido pelo teste. M3 morre pelo motivo correto no carregamento do grafo, antes do teste de dependência. M5 falha no teste estrutural ao acrescentar uma segunda operação, mesmo sendo um `RunPython.noop`. `app/ponto/tests/test_procedencia_batida.py:95` · `app/ponto/tests/test_procedencia_batida.py:100` · `x_red.txt:7` · `x_red.txt:23` · `x_red.txt:26` · `x_red.txt:28` |
| **Selfie** | A main passa, como deve passar uma prova de preservação. M4 falha ao tornar a selfie S84 exigível aos 91 minutos. Já havia cobertura da dispensa para PWA. `app/ponto/tests/test_procedencia_batida.py:107` · `app/ponto/tests/test_selfie_ausente_juiz.py:45` · `x_red.txt:3` · `x_red.txt:24` |
| **Mutante c2 de `lookup_choices`** | O recorte comprova a candidata e o RED do filtro por falta da opção em M1. A execução Django do mutante que restaura `lookup_choices` fica [nao verificado]. `app/ponto/tests/test_procedencia_batida.py:55` · `app/ponto/tests/test_procedencia_batida.py:61` · `x_red.txt:2` · `x_red.txt:14` |

### 7. Efeito sobre batidas existentes

Pela leitura do código, **nenhuma mudança de cálculo, dinheiro, selfie, vigia, veredito de célula ou competência exportada** decorre da nova choice. A chave persistida é a mesma, a seleção de batidas apuráveis lê retratação e janela, e a competência entregue lê a exportação vigente. O efeito sobre registros existentes é de validação e apresentação, inclusive no texto de PDFs gerados depois da mudança. A comparação de valores na frota, a divisão das S84 com e sem pergunta e a suíte inteira ficam [nao verificado]. `app/ponto/models.py:49` · `app/ponto/turnos.py:3023` · `app/ponto/services/fechamento.py:252` · `app/ponto/registro_batida.py:116` · `app/ponto/management/commands/vigia_plantio_overnight.py:73` · `app/ponto/services/veredito_celula.py:420` · `app/folha/export.py:668` · `app/relatorios/pdf_espelho.py:650`

## 13/12 15:43 · sessao 22302424f64d · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: suite e certificação pelo Code, seguida da verificação pelo opus | onde: bin/tests/test_leis_indice.sh:115

O selo local passou com os **350 IDs cobertos**. O índice ganhou **130 entradas ATO e 8 vínculos com leis existentes**, preservando os títulos e todas as linhas anteriores. A base e a cópia final têm zero IDs em comum entre os dois blocos. O selo agora compara IDs literais, valida os destinos na tabela de leis e preserva `item N`, `(i)/(ii)` e intervalos. As outras três checagens ficaram idênticas à base. `app/docs/LEIS.md:212`, `app/docs/LEIS.md:402`, `app/docs/LEIS.md:528`, `app/docs/LEIS.md:537`, `bin/tests/test_leis_indice.sh:36`, `bin/tests/test_leis_indice.sh:88`, `bin/tests/test_leis_indice.sh:115`

Dos 11 pares do anexo, três foram para ATO após o cotejo:

- `LU-17` escolhe o nome da nascente como motivo. A L-007 exige o registro do motivo. `app/docs/CORTES.json:1652`, `app/docs/LEIS.md:65`, `app/docs/LEIS.md:436`
- `DST-L2-1800` fixa a consulta do cartório ao juiz `dia_sem_trabalho`. A L-061 rege a leitura da célula ou ata pelos consumidores. `app/docs/CORTES.json:1991`, `app/docs/LEIS.md:97`, `app/docs/LEIS.md:480`
- `CORTE-CADERNO-1330-3-DONO-DO-DIA` fixa o próprio dia e seus insumos como unidade de classificação. A L-099 atribui o destino por categoria. `app/docs/CORTES.json:2198`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:489`

**RED observado.** Na base `2a8c89fd6d965c71a9e1fc208569e89eb9015e85`, o selo retornou `rc 1`, `RED (1)`, com 138 IDs ausentes. Com o índice completo e o leitor antigo, ainda retornou `rc 1` por 13 IDs rejeitados pela regex. Com a cura, retornou `rc 0` antes e depois dos mutantes. `bin/tests/test_leis_indice.sh:25`, `bin/tests/test_leis_indice.sh:36`, `bin/tests/test_leis_indice.sh:75`, `bin/tests/test_leis_indice.sh:115`

| Mutante | Motivo do `RED (1)`, `rc 1` |
|---|---|
| `bin/mutantes_m1_leis/01.patch:4` | Apaga `O168-JUIZ-CSF`. O selo acusa o ID simples ausente. |
| `bin/mutantes_m1_leis/02.patch:4` | Apaga `RESPOSTAS-COERENCIA-1.1`. O selo acusa o ID com ponto, por inteiro. |
| `bin/mutantes_m1_leis/03.patch:4` | Apaga `MODO-COMUM-PASSADO-SEM-TURNO (…)`. O selo acusa o ID inteiro, incluindo espaços, parênteses, vírgula e minúsculas. |
| `bin/mutantes_m1_leis/04.patch:4` | Troca o destino por `L-999`. O selo acusa lei fora da tabela. |
| `bin/mutantes_m1_leis/05.patch:4` | Deixa `LU-10` só em prosa. O selo acusa declaração ausente. |
| `bin/mutantes_m1_leis/06.patch:4` | O leitor imprime `OK` e depois lança erro. A saída do Python com erro deixa o selo vermelho. |
| `bin/mutantes_m1_leis/07.patch:4` | O leitor encerra com sucesso e captura vazia. O selo acusa falha do leitor. |
| `bin/mutantes_m1_leis/08.patch:4` | Declara `E3-V10-QUAL-MAIN` também em ATO. O selo acusa presença nos dois blocos. |
| `bin/mutantes_m1_leis/09.patch:4` | Retira a seta para `L-129`. O selo acusa mapeamento ausente. |
| `bin/mutantes_m1_leis/10.patch:4` | Aponta para `L-999` e põe uma linha com esse número fora da tabela de leis. O selo acusa lei fora da tabela. |

Suite do Code, verificação do opus, execução no main e produção [nao verificado]. [nao verificado]

## 13/12 15:41 · sessao f51d64042b25 · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

RESUMO: achado | proximo: rodar o RED e os quatro mutantes no Chromium nas duas cascas | onde: app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:164

- **D1.** `ignorada_intervalo` mostra “Este toque não foi registrado. ” seguido de `d.mensagem` intacta. O `status` seleciona o ramo e `textContent` renderiza o rótulo. O teste usa a mesma mensagem nos dois avisos e verifica que a tag `<em>` permanece literal. [Ramo do conflito](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:175) · [Renderização](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:157) · [Asserções](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:153) [nao verificado]
- **D2.** `ja_registrada` exibe somente `d.mensagem`. O diff se limita ao ramo dos avisos e à cobertura de teste. `ok`, confirmação indeterminada, erro HTTP, offline e os dois escritores da API permanecem como na base. [Tratamento 2xx](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:169) · [HTTP e offline](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:371) · [API core](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/api/views_core.py:669) · [API](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/api/views.py:680) [nao verificado]
- **D3.** A cobertura nas duas cascas volta a exigir verde `#16a34a` para `ok` com tipo `E` e confirmação indeterminada para `ok`, `ja_registrada` e `ignorada_intervalo` sem mensagem. [Cor](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:141) · [Ausência de mensagem](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:157) [nao verificado]
- **D4.** Executei o JavaScript da batida com DOM e POST simulados, reaproveitando as asserções do teste. Na base, só `ignorada_intervalo` falhou, pela ausência da frase de recusa. Na entrega, as três funções de teste passaram na sondagem isolada. [RED](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:170) [nao verificado]

### Mutantes

Cada patch passou em `git apply --check` sobre a entrega. As falhas abaixo foram observadas na sondagem isolada. [Asserções de cor](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:146) · [Asserções de aviso e texto](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:168) [nao verificado]

**M1.** Retira a frase de recusa. Falha em `ignorada_intervalo` pelo texto incompleto. [Teste](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:170) [nao verificado]

```diff
diff --git a/templates/ponto/bater_ponto_v2.html b/templates/ponto/bater_ponto_v2.html
--- a/templates/ponto/bater_ponto_v2.html
+++ b/templates/ponto/bater_ponto_v2.html
@@ -174,5 +174,5 @@
       if(d.status==='ja_registrada'){ v2Aviso(d.mensagem); return; }
       if(d.status==='ignorada_intervalo'){
-        v2Aviso('Este toque não foi registrado. ' + d.mensagem);
+        v2Aviso(d.mensagem);
         return;
       }
```

**M2.** Acrescenta a recusa a `ja_registrada`. Falha pelo texto excedente. [Teste](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:170) [nao verificado]

```diff
diff --git a/templates/ponto/bater_ponto_v2.html b/templates/ponto/bater_ponto_v2.html
--- a/templates/ponto/bater_ponto_v2.html
+++ b/templates/ponto/bater_ponto_v2.html
@@ -172,5 +172,5 @@
     if(d && typeof d.mensagem==='string'){
       if(d.status==='ok'){ v2Sucesso(d.tipo, d.mensagem); return; }
-      if(d.status==='ja_registrada'){ v2Aviso(d.mensagem); return; }
+      if(d.status==='ja_registrada'){ v2Aviso('Este toque não foi registrado. ' + d.mensagem); return; }
       if(d.status==='ignorada_intervalo'){
         v2Aviso('Este toque não foi registrado. ' + d.mensagem);
```

**M3.** Força laranja para `E`. Falha com `#FF6B00` onde o teste espera `#16a34a`. [Teste](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:146) [nao verificado]

```diff
diff --git a/templates/ponto/bater_ponto_v2.html b/templates/ponto/bater_ponto_v2.html
--- a/templates/ponto/bater_ponto_v2.html
+++ b/templates/ponto/bater_ponto_v2.html
@@ -161,5 +161,5 @@
   }
   function v2Sucesso(tipo, texto){
-    var verde=(tipo==='E'); [nao verificado]
+    var verde=false; [nao verificado]
     v2TelaCheia('<div style="width:84px;height:84px;border-radius:50%;display:flex;align-items:center;justify-content:center;margin-bottom:16px;background:'+(verde?'#dcfce7':'#fff3e0')+';"><svg width="44" height="44" viewBox="0 0 24 24" fill="none" stroke="'+(verde?'#16a34a':'#FF6B00')+'" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M5 13l4 4L19 7"/></svg></div>', texto); [nao verificado]
   }
```

**M4.** Mostra sucesso nos três status conhecidos quando falta `mensagem`. Os três casos falham na asserção do ícone de aviso. [Teste](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:168) [nao verificado]

```diff
diff --git a/templates/ponto/bater_ponto_v2.html b/templates/ponto/bater_ponto_v2.html
--- a/templates/ponto/bater_ponto_v2.html
+++ b/templates/ponto/bater_ponto_v2.html
@@ -170,4 +170,8 @@
     var d;
     try{ d=await r.json(); }catch(_){}
+    if(d && d.mensagem===undefined && (d.status==='ok' || d.status==='ja_registrada' || d.status==='ignorada_intervalo')){
+      v2Sucesso(d.tipo, '');
+      return;
+    }
     if(d && typeof d.mensagem==='string'){
       if(d.status==='ok'){ v2Sucesso(d.tipo, d.mensagem); return; }
```

### Dúvidas

O smoke parou na importação de `django.test`. O RED em `base.html` e `base_app.html`, os quatro mutantes nessas cascas, a suíte completa e a leitura do novo aviso em produção seguem **[nao verificado]**. [Importação](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:12) · [Cascas](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_camera_alternativa_previa.py:38) [nao verificado]

## 13/12 15:40 · sessao c801405e5855 · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: redesenhar a baixa em codex_ws e pedir corte se for para aceitar PIDs opacos | onde: x_texto_corrigido.txt:8

1. **Redesenhar a baixa.** A PARADA 3(c) dispara pelo mesmo `onde` e pelo placar 1 → 1. O recorte para cópias íntegras e listadas já foi feito. A sonda achou 107 candidatas pelos sinais legíveis e 89 PIDs opacos. `remove > 0` com a guarda completa segue [nao verificado]. `CLAUDE.md:212–226`, `app/docs/CORTES.md:636`, `x_conferencia_5.md:1`, `x_conferencia_6.md:1`, `x_texto_corrigido.txt:6`, `x_medida_guardas.txt:12–16`

2. **nao existe** na cópia e no dado fornecido. A unidade roda como usuário, o `pwdx` já usado omite PIDs ilegíveis e `docker top` cobre PIDs de contêiner. O `cwd` do `bash` e do `login` de root do host ficou ilegível. `bin/hasner-relato.service:7–15`, `bin/relato.sh:48`, `bin/rc_sem_colher.py:478–484`, `bin/deploy.sh:334`, `x_medida_guardas.txt:12–16`

3. **A lacuna é herdada.** O produtor já ignora leituras inconclusivas. Pela leitura permissiva de “as demais guardas ficam”, a fatia pode manter essa conduta e contar os opacos. Pela leitura literal da proibição de tocar cópia em uso, a contagem só registra a dúvida. Recriar a cópia pelo Git atende uma chamada futura e deixa o `cwd` antigo no inode anterior. A L-004 manda aplicar a condição literal, e o BACKLOG registra uma cópia preservada por processo ilegível. Baixar sob essa dúvida exige corte explícito do Ronald. `bin/retencao_disco.py:103–131`, `bin/retencao_disco.py:293–325`, `x_aval_literal.txt:1`, `x_conferencia_6.md:3`, `bin/codex_pergunta.sh:860–870`, `app/docs/LEIS.md:62`, `app/docs/BACKLOG.md:3338`

4. **(g)** Preservar as guardas. No seco e antes de apagar, inclusive sob o nome temporário, vetar a cópia se `argv`, `cwd`, `fd` ou `maps` indicar uso, ou se algum PID vivo opaco ficar sem prova de exclusão. `x_aval_literal.txt:1`, `x_conferencia_6.md:5–7`, `bin/retencao_disco.py:307–324`

**Pergunta ao Ronald.** Você mantém o veto por cópia ou autoriza uma exceção explícita para os PIDs opacos? `CLAUDE.md:219–221`, `x_aval_literal.txt:1`

- **A. Manter o veto e redesenhar a prova.** Adia a liberação dos 8,43 GiB candidatos até haver prova por cópia. `x_medida_guardas.txt:15`, `x_conferencia_6.md:5`
- **B. Autorizar a baixa com os opacos contados na trilha.** Pode liberar até 8,43 GiB da amostra, aceitando o risco de quebrar aberturas relativas de um processo vivo. `x_medida_guardas.txt:15`, `x_conferencia_6.md:3`, `x_texto_corrigido.txt:8`

## 13/12 15:37 · sessao 068dfbb30bc5 · DP-LOTE-SEM-TRAVA · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: serializar a escrita da API e selar a corrida no PostgreSQL | onde: app/api/views.py:1957

### BLOQUEIO

**A obra abre um ciclo Chamado ↔ Justificativa com o POST da API.** O lote agora trava o Chamado vivo com `FOR UPDATE` antes de travar a Justificativa. A API pode atualizar essa mesma Justificativa, preencher `chamado_origem` antes nulo e ficar esperando o `KEY SHARE` da FK no Chamado. O lote fica esperando a linha que a API já atualizou. No cron, a mesma inversão pode ocorrer com a chave única da pendente durante o `INSERT`. O escritor da API é herdado. A obra criou esses pares de concorrência no lote e no cron. O efeito do ciclo é abortar uma operação. Ocorrência em produção, dinheiro errado, mudança em exportada e corrupção silenciosa por esse ciclo [nao verificado]. `app/api/urls.py:84` · `app/api/views.py:1949–1966` · `app/ponto/models.py:176–195` · `app/ponto/views.py:1981` · `app/ponto/services/justificativa.py:131–150,338–345` · `app/chamados/models.py:3223–3225` · `app/ponto/management/commands/processar_alertas_turno.py:397–409`

### Os três bloqueios do laudo

1. **Retorno × falta comum, fechado.** O lançador pega Empresa e Colaborador antes de consultar ou inserir a falta. O retorno já tem o Colaborador e reaproveita a trava. Quem chega depois relê o fato. Justificativa e faltas seguem no mesmo `atomic`. O recorte informa 121 testes verdes e mutantes da trava e da divisão do retorno vermelhos. Sobram os caminhos herdados de férias e do cron com vários colaboradores. Férias usam outro tipo na chave. `app/ponto/services/ausencia.py:75–85,437–448,477–487` · `app/ponto/models.py:839–845` · `app/ponto/services/regularizacao.py:89–126` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:961–988,991–1019` · `app/ponto/management/commands/marcar_abandono_provisorio.py:22,76` · `x_red.txt:2,31,35`
2. **Fronteira do cron, fechada.** Anúncio e apontamento começam após o commit da criação. O teste mede `(True, 1)` na entrada e o recorte registra vermelho para o mutante que só antecipa o apontamento. Se o apontamento falha, ficam a Justificativa e sua origem. Se falha após gravar o ponteiro, ele também fica. Sobram a guarda do ponteiro lida antes da trava e o `pos_20` que impede nova tentativa. Falha no `stdout` ainda impede apontar. `app/ponto/management/commands/processar_alertas_turno.py:315–323,397–429` · `app/chamados/services/vinculos.py:81–90` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:1182,1236–1241` · `x_red.txt:32,34`
3. **Perda dos dias anteriores, fechada para Ausência e Justificativa sob `atomic`.** A preparação tem savepoint próprio e cada dia tem o seu. O recorte registra vermelho para voltar ao savepoint único e para continuar após erro. Sobra a exposição herdada da Batida sob transação externa. A leitura do colaborador da Batida agora também é capturada pelo sinal. `app/ponto/signals.py:104–119,172–209` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:617–659` · `x_red.txt:3,30,33`

### Sinal

- **Com isolamento**, erro Python ou SQL ao ler o colaborador ou calcular os dias deixa zero dias julgados. Erro no primeiro dia deixa zero lavras anteriores. No segundo, preserva a primeira. No último, preserva todas as anteriores. O trecho que falhou volta, os dias seguintes ficam sem tentativa e o fato que disparou o sinal pode confirmar. O sinal retorna normalmente e registra um `ERROR` com `operacao=julgar_celula`, ID do fato, causa e traceback. `app/ponto/signals.py:104–119,184–209` · `app/core/observ.py:73–91` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:617–643`
- **Lavra adiada.** Os callbacks de dias anteriores sobrevivem até o commit externo. O rollback do savepoint do dia descarta o callback registrado nele. Há uma distinção dentro do cartório. Ele pode desfazer a tentativa interna e **depois** agendar um novo julgamento para o mesmo dia. Se o savepoint do dia confirmar, esse callback roda após o commit. Falha no callback ocorre fora do sinal e passa pelo `robust=True`. `app/ponto/signals.py:113–119` · `app/ponto/services/cartorio.py:2428–2435,2495–2499` · `app/chamados/services/trava_do_colaborador.py:20` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:629–636`
- **Em autocommit**, a exceção ainda para o laço e é registrada. O fato salvo e as lavras já confirmadas ficam. O dia que falhou só desfaz o trecho coberto pelo próprio `atomic` do cartório. **Batida sob transação externa** segue sem savepoint do sinal. Erro Python capturado pode deixar escrita parcial do dia. SQL que escape do isolamento interno pode comprometer a transação externa. A resposta final de cada chamador nesse caso [nao verificado]. `app/ponto/signals.py:104–119,172–181` · `app/ponto/services/cartorio.py:2426,2480–2499` · `app/core/observ.py:128–137`

### Ordem, leitores e custo

- **Ordem.** Lote, avulsa e rejeições acessórias de web/sync fazem Colaborador → Disputa → Chamado → Justificativa. O fecho DST conserva a ordem do chamador. Cron, saída informada e retorno passam a tomar o mesmo prefixo. O retorno segue para Ausência e lavra da Célula, com possível lavra da Justificativa antes das faltas. O cartório direto toma Empresa → Colaborador. Com Colaborador já preso, evita pedir Empresa e adia a lavra quando precisa dela. Aprovação e materialização de Justificativa já travam os donos primeiro. Lançamento e edição ordinários de Ausência tomam os donos antes da linha, e a edição ordinária de Célula toma Colaborador antes da Célula. O ciclo demonstrado acima passa pela FK da API. Censo exaustivo das demais combinações [nao verificado]. `app/ponto/services/justificativa.py:150,161–165,310–312,338–345,505–507` · `app/ponto/services/entrada_sincronizada.py:42–55` · `app/ponto/services/triagem_batida.py:264–276,604–618` · `app/ponto/services/regularizacao.py:89–138` · `app/ponto/services/ausencia.py:75–100,442` · `app/ponto/portas/celula.py:701–712` · `app/ponto/services/cartorio.py:1055–1091,2440–2447`
- **Leitores do retorno.** Na mesma transação, `ch.analisar()` acorda o cartório pelo sinal do Chamado. A leitura já enxerga a Justificativa pendente e as faltas escritas. Se a lavra foi adiada, a Célula ainda tem a ata anterior. O cálculo dos minutos da falta lê a escala e o DNA. O consumidor de Ausência roda após o commit, depois do callback de lavra daquele save. Outra conexão pode ver os fatos novos com a ata antiga entre o commit e o callback. O TXT lê o veredito persistido para decidir retenção, logo essa janela alcança uma porta de produção. Resultado diferente no TXT, valor errado ou alteração efetiva de exportada [nao verificado]. `app/ponto/services/regularizacao.py:93–142` · `app/chamados/models.py:313,867–874` · `app/chamados/signals.py:222–230` · `app/ponto/models.py:890–900` · `app/escala/utils.py:2419–2430` · `app/ponto/signals.py:288–316` · `app/folha/export.py:1093–1098,1403,1437–1454`
- **Consultas.** O isolamento acrescenta `2 + 2N` comandos de controle para `N` dias bem-sucedidos contra zero na base do diff, e `2N` a mais que a c5. Falha na preparação custa 3. Falha no dia `k` custa `2k + 3`. São zero consultas de dados novas pelo isolamento. O topo de cron, retorno e saída informada acrescenta três `SELECT` de trava por entrada. No lote DP, são cinco leituras na seleção de um item pendente contra uma na base. O sinal de Batida acrescenta zero savepoints. A rejeição acessória web/sync ficou mais cara quando há Justificativa vinculada. Contagem líquida do cartório, callbacks e tetos medidos neste hash [nao verificado]. `app/ponto/signals.py:104–119,172–181` · `app/chamados/models.py:3201–3225` · `app/ponto/services/justificativa.py:131–150,338–345` · `app/ponto/views.py:1975–1987` · `app/ponto/tests/test_selo_chokepoint_escrita.py:343–354,462–489`

### FILA

O `save()` integral da API já podia sobrescrever uma decisão concorrente em silêncio. O admin editável e a reabertura de uma Justificativa terminal sem saída também são herdados e têm portas de produção. O efeito em dinheiro ou exportada desses casos [nao verificado]. A identidade Git da cópia e a reprodução independente dos REDs [nao verificado]. `app/api/views.py:1949–1957` · `app/ponto/admin.py:18–22` · `app/config/urls.py:24` · `app/ponto/services/regularizacao.py:104–108` · `x_red.txt:1–4`

## 13/12 15:37 · sessao feea1f9ef28e · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar os selos e integrar a porta v2 | onde: bin/tests/test_acorda_cadeia_v2.sh:318

- **D1.** `--confere`, a ACORDA e o juiz da colheita usam o mesmo validador. Ele confere a fase e a capacidade de todos os elos, inclusive a cabeça. Cada `lanca.sh` declara uma chamada literal. A ACORDA executa os argumentos validados e publica o recibo. `bin/acorda.py:125`, `bin/acorda.py:166`, `bin/acorda.py:478`, `bin/acorda.py:526`
- **D2.** O avanço exige recibo zero e `LANCADO` do par exato. Um recibo posterior não encobre o primeiro vermelho nem a primeira lacuna. `bin/acorda.py:303`, `bin/rc_sem_colher.py:275`
- **D3.** O verificador devolve à sessão com o resultado da primeira linha do laudo, inclusive verde. Laudo ausente, inválido ou anterior ao lançamento tem motivo próprio. `bin/acorda.py:274`, `bin/acorda.py:336`
- **D4.** O juiz existente barra mão única e `NAO SEI` antes de lançar qualquer verificador. `bin/acorda.py:293`, `bin/acorda.py:320`
- **D5.** A colheita comum preserva conteúdo, inode e mtime do plano armado. A troca exige `--transicao <SHA-256 do PROXIMO lido>` sob `lanca.lock`. Use `ausente` quando ainda não houver publicação. `bin/colher_rc.py:114`, `bin/colher_rc.py:132`, `bin/colher_rc.py:176`, `bin/tests/test_colher_rc.sh:419`
- **D6.** O rc 75 devolve sem avanço e distingue `LIMITE`, `SEM_VAGA` e vez da suite quando há evidência. O teto continua em 180 s desde a publicação. `bin/acorda.py:244`, `bin/rc_sem_colher.py:160`, `bin/rc_sem_colher.py:368`
- **D7.** Os dois selos passaram localmente. Os casos da outra mão afetados são `caso_1` a `caso_15`, `caso_18` a `caso_21`, `caso_23` e `caso_24` da ACORDA, o grupo `c_enc_*` que usa `_enc_cena` com encadeamento, e `caso_espera_pendente` e `caso_espera_pendente_vence` do juiz. Execução desses selos, integração com a porta, rota real, B3 e aceite de produção [nao verificado]. `bin/tests/test_acorda_cadeia_v2.sh:318`, `bin/tests/test_colher_rc.sh:687`, `bin/tests/test_acorda.sh:179`, `bin/tests/test_acorda.sh:683`, `bin/tests/test_acorda.sh:815`, `bin/tests/test_codex_pergunta.sh:1170`, `bin/tests/test_rc_sem_colher.sh:1059`, `bin/tests/test_rc_sem_colher.sh:1079`
- **D8.** Na execução local, os REDs falharam na base e com seus mutantes, e passaram na versão entregue. O mutante adicional de D6 tratou 75 como rc genérico e perdeu o motivo. `bin/tests/test_acorda_cadeia_v2.sh:125`, `bin/tests/test_acorda_cadeia_v2.sh:169`, `bin/tests/test_acorda_cadeia_v2.sh:217`, `bin/tests/test_acorda_cadeia_v2.sh:242`, `bin/tests/test_acorda_cadeia_v2.sh:262`, `bin/tests/test_colher_rc.sh:419`

Cada trecho abaixo é um mutante independente, na ordem D1, D4, D2, D3 e D5.

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -150,2 +150 @@
-    if (comando.parent not in (raiz / 'bin', _BIN) or not _arquivo(comando)
-            or tipo not in _COMANDOS.get(comando.name, ())):
+    if comando.parent not in (raiz / 'bin', _BIN) or not _arquivo(comando):
@@ -320,2 +319,0 @@
-            if tipo == 'verificador' and (motivo := _mao(raiz, sha)):
-                return Estado(None, consumidos, (rc, motivo))
@@ -334,2 +333,0 @@
-        if not _zero(texto):
-            return Estado(None, consumidos, (rc, _motivo_rc(rc, texto, tipo)))
@@ -336,2 +335,0 @@
-        if tipo == 'verificador':
-            return Estado(None, consumidos, (rc, _motivo_laudo(comandos[passo].laudo, lancado)))
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -136 +135,0 @@
-            publica_plano = False
```

## 13/12 15:36 · sessao fde01418b629 · DP-LOTE-SEM-TRAVA · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: adiar o push indireto do cartório e provar o rollback com sinal real | onde: app/ponto/management/commands/detectar_ausencias.py:788

**BLOQUEIO**

- **3. O lote pode disparar push antes de confirmar a rejeição.** A obra passou a executar o `save` do lote dentro do `atomic` do item. O sinal pode julgar um furo e chamar o emissor, que envia push à supervisão imediatamente. O emissor já existia. A obra colocou esse envio antes do commit da rejeição do lote. Se o item ou o savepoint da lavra voltar depois do envio, o aviso pode apontar para chamado desfeito. Os testes de rollback e push do lote substituem `_julgar_dias` no setup. A escrita financeira, a alteração de exportada e a ocorrência em produção ficam [nao verificado]. `app/ponto/services/justificativa.py:330–346` · `app/ponto/signals.py:113–118,204–209` · `app/ponto/services/cartorio.py:2093–2114` · `app/ponto/management/commands/detectar_ausencias.py:786–797` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:82–87,363–398`

**FILA**

- **1–2. Ainda há escritores que podem desfazer a primeira decisão.** A API lê a pendente sem trava e salva a linha inteira, podendo apagar silenciosamente status, autor e hora de uma decisão concorrente. O retorno valida o turno órfão antes da trava e pode reabrir uma terminal sem saída. A triagem de saída pode repor `pendente`. A materialização pode aprovar uma terminal e gravar saída. O apontamento do chamado lê a guarda antes da trava. São portas de produção e comportamentos herdados. Valor errado em folha ou alteração de exportada [nao verificado]. `app/api/views.py:1949–1967` · `app/ponto/services/regularizacao.py:56–66,89–108` · `app/ponto/services/triagem_batida.py:264–276` · `app/ponto/services/justificativa.py:505–549` · `app/chamados/services/vinculos.py:81–90`
- **4. Parte das corridas pode ficar verde sem espera no banco.** `_disputar` libera o vencedor antes de executar um SQL que pode ser de outra trava. A corrida nova retorno × falta exige bloqueio observado pelo PostgreSQL, mas o timeout SQL de 8 s pode vencer antes da janela de observação de 10 s. São lacunas dos selos da obra, sem escritor de produção. Oscilação observada [nao verificado]. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:46–72,219–244,920–964`

**Demais respostas**

1. **Campos e leitores.** O DP grava `status`, `aprovada_por`, `aprovada_em`, `motivo_rejeicao` e `atualizado_em`. O painel trata autor e hora como decisão, a API exibe o motivo, e o cartório e o card “hoje” leem os carimbos. DST, sync e batida web gravam `status` e acrescentam o motivo à `descricao`, que o colaborador lê. Cron, retorno e triagem escrevem a identificação do turno (`colaborador`, `data_turno`, `batida_entrada`), `tipo` e a descrição. Retorno e triagem informam `saida_informada`, que a aprovação usa. Na criação o modelo carimba `criado_em` e `atualizado_em`. O cron grava `chamado_origem` e a porta de vínculos grava o ponteiro inverso e o `atualizado_em` do chamado. O DST lê os dois vínculos. `app/ponto/services/justificativa.py:173–202,283–346` · `app/ponto/models.py:141–184` · `app/ponto/views.py:1815–1820` · `app/ponto/services/cartorio.py:411–414` · `app/api/views.py:2043–2047` · `app/templates/ponto/partials/painel_justificativa.html:25–36` · `app/ponto/management/commands/processar_alertas_turno.py:397–427` · `app/ponto/services/regularizacao.py:93–108` · `app/ponto/services/triagem_batida.py:264–276` · `app/chamados/services/vinculos.py:63–90`
2. **Quem perde.** Entre lote, avulsa, aprovação e auto-rejeições, a releitura da pendente preserva a primeira decisão. O lote conta “já decidida”, a avulsa avisa “já foi processada”, e a aprovação em lote ainda pode contar erro se perder depois da pré-checagem. Aprovação vencedora pode gerar saída. DST perdedor fica sem ocorrência de rejeição. Sync e triagem podem concluir o chamado mesmo quando perdem a decisão. O cron reutiliza a linha existente, sem novo anúncio. `app/ponto/services/justificativa.py:161–168,201–229,305–346,405–409,445–449` · `app/ponto/views.py:1859–1918,1981–1999` · `app/ponto/services/cartorio.py:1137–1138` · `app/ponto/services/entrada_sincronizada.py:34–74` · `app/ponto/services/triagem_batida.py:598–618` · `app/ponto/management/commands/processar_alertas_turno.py:399–429`
3. **Falha e efeitos.** Falha no `save` desfaz o item e o lote segue. Os pushes de rejeição do lote aguardam o commit. A avulsa tem efeitos após o `atomic` local. O sinal isola cada dia e para no primeiro erro. A obra passou a registrar e absorver a falha acessória na web, a continuar a dissolução no sync e a absorver falha de apontamento no cron. Falha na criação do cron ainda sobe. `app/ponto/views.py:1975–1994` · `app/ponto/services/justificativa.py:445–492` · `app/ponto/signals.py:104–118` · `app/ponto/services/triagem_batida.py:604–618` · `app/ponto/services/entrada_sincronizada.py:42–77` · `app/ponto/management/commands/processar_alertas_turno.py:397–429`
4. **REDs.** O recorte informa 121 verdes na candidata e vermelhos na base e nos mutantes. A leitura localiza as asserções-alvo da c6: lavra anterior (01), espera pelo dono (02), autocommit na entrada (03), parada no erro (04), linha preservada (05) e rollback do retorno (06). C10 conserva a prova da virada e perde a checagem simulada da ordem. Primeira asserção observada por mutante, tetos medidos e identidade Git da cópia [nao verificado]. `x_red.txt:2–35` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:632–637,961–964,1018–1019,1236–1239` · `app/ponto/tests/test_dia_batida_leitores_c10.py:267–287`
5. **Visível ao DP.** PKs equivalentes contam uma vez, decididas ganham contagem própria e inexistentes ganham texto explícito de erro. A permissão continua `avaliar_justificativas`; o filtro por empresa pertence à fila, e a ação continua por PK. `app/ponto/views.py:1780–1798,1963–2000` · `app/ponto/services/justificativa.py:338–346`
6. **Autoridade.** `_gravar_rejeicao` concentra os caminhos tocados. O DST mantém sua seleção por vínculo e o portão existente. O `exists()` novo só classifica a resposta do lote. Os escritores herdados acima continuam alcançáveis. `app/ponto/services/justificativa.py:283–346,391–409` · `app/ponto/views.py:1981–1986`

## 13/12 15:36 · sessao 7a9928e29705 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fechar a guarda por cópia e provar ao menos uma elegível em seco sob a unidade | onde: x_texto_corrigido.txt:8

**Antes do construtor.** O aval exige preservar as guardas e proíbe tocar cópia em uso. As guardas atuais mais `maps` legíveis ainda deixam escapar um processo cujo único vínculo seja um `cwd` ilegível. Contar PIDs opacos registra a lacuna. Se um processo de root estiver nesse diretório, a baixa pode quebrar suas próximas aberturas de arquivos relativos. O wrapper recompõe os arquivos para uma chamada futura, em outros inodes. Ocorrência concreta [nao verificado]. `x_aval_literal.txt:1` `x_texto_corrigido.txt:8` `bin/retencao_disco.py:293–325` `bin/codex_pergunta.sh:853–870`

A menor guarda é vetar **por cópia**: completar a leitura dos PIDs opacos com um leitor autorizado ou comprovar que eles não alcançam aquela cópia. Se a dúvida persistir, ela fica. As 107 passaram pelos sinais legíveis, com 89 opacos. Que alguma passe pela guarda completa está [nao verificado]. `x_medida_guardas.txt:4–16` `x_conferencia_5.md:5`

**No diff.** O plano já inclui FDs. Aplicar a mesma guarda no seco e na reconferência sob o nome temporário, antes de apagar. `bin/retencao_disco.py:126–131` `bin/retencao_disco.py:307–324`

A janela de leitura de `bin/retencao_disco.py:97–239` excedeu o limite pedido.

## 13/12 15:35 · sessao 40bd258ef85d · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: explicitar no aviso de conflito que o toque atual não foi gravado, preservando a mensagem da API | onde: app/templates/ponto/bater_ponto_v2.html:174

## BLOQUEIO

- **Criado pela obra — `ignorada_intervalo` perdeu a confirmação de que o toque atual foi descartado.** A main dizia “Não registramos esta batida. Você bateu há pouco.” A candidata mostra só a frase sobre a marca anterior, por exemplo “Saida ja registrada as 08:03. Aguarde um instante antes de bater de novo.” O ícone continua sendo de aviso, mas o texto permite entender que o toque acabou de ser registrado, especialmente quando as duas marcas teriam o mesmo minuto na tela. A recusa é real no código. Confusão observada em produção [nao verificado]. Cabe explicitar a recusa pelo próprio `status`, preservando `d.mensagem` como texto. [Diff fornecido da obra] · [Tela v2](app/templates/ponto/bater_ponto_v2.html:174) · [Mensagem da API](app/api/views_core.py:674) · [Recusa da gravação](app/ponto/registro_batida.py:219)

## 1. D1 a D5

| Decisão | Veredito |
|---|---|
| **D1** | **Cumprida.** `ok` usa `d.tipo` no ícone e `d.mensagem` no rótulo. A confirmação online usa a hora já formatada pelo servidor. `app/templates/ponto/bater_ponto_v2.html:157`, `:162`, `:173` |
| **D2** | **Cumprida literalmente.** Os dois avisos passam `d.mensagem` a `textContent`. A perda de clareza no conflito está no bloqueio acima. `app/templates/ponto/bater_ponto_v2.html:157`, `:174` |
| **D3** | **Cumprida para os retornos da API.** `status` escolhe o visual. JSON ilegível ou status ausente ou desconhecido cai em confirmação indeterminada. O diff preserva os ramos de erro HTTP e offline. `app/templates/ponto/bater_ponto_v2.html:169`, `:370`, `:374`, `:387` |
| **D4** | **Cumprida nos 200 diretos da batida.** Um POST, retorno após agendar o painel em 3.000 ms e nenhuma chamada de enfileiramento nesse caminho. A sonda mede o agendamento e intercepta o callback. `app/templates/ponto/bater_ponto_v2.html:160`, `:365`, `:370` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:45`, `:128` |
| **D5** | **Cumprida no diff fornecido.** Ele contém apenas o template e o teste, e os dois blobs da cópia correspondem aos do diff. A cópia veio sem metadados Git, então a comparação integral com a main e a identidade do commit [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:150` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:112` |

## 2–3. Quem escreve, quem lê e quais 2xx existem

O Caddy da cópia encaminha `/api/ponto/*` ao core. A outra configuração também registra `POST /api/ponto/bater/`, por `api/views.py`. As duas views escrevem a resposta. `registrar_batida` escreve ou reaproveita a marca, e `resposta_se_reutilizada` monta o corpo quando há reaproveitamento pela porta. No v2, `r.ok` abre a leitura do corpo, `status` escolhe o visual, `tipo` colore o sucesso e `mensagem` fornece o rótulo. `sucesso`, `em_disputa`, `motivos_disputa` e `aviso` ficam fora dessa leitura. `Caddyfile:8` · `app/api/urls_core.py:14` · `app/api/urls.py:67` · `app/ponto/registro_batida.py:192`, `:223` · `app/ponto/services/resposta_batida.py:21` · `app/templates/ponto/bater_ponto_v2.html:169`, `:370`

| HTTP 200 do POST | O que a tela v2 mostra |
|---|---|
| **`ok`, marca nova, sem ou com disputa** | Check verde para `E`, laranja para `S`, e “Entrada/Saída registrada às HH:MM”. Com disputa, o check e a frase são os mesmos. `app/api/views_core.py:738`, `:782` · `app/api/views.py:749`, `:793` · `app/templates/ponto/bater_ponto_v2.html:162`, `:173` |
| **`ja_registrada`, repetição detectada antes da porta** | Ícone de aviso e “Entrada/Saída já registrada às HH:MM” da marca existente. A busca é pelo tipo enviado, na janela de ±5 minutos do instante efetivo. `app/api/views_core.py:519` · `app/api/views.py:535` · `app/templates/ponto/bater_ponto_v2.html:166`, `:174` |
| **`ja_registrada`, reaproveitamento pela porta** | O mesmo aviso, com tipo e hora da marca reaproveitada. Inclui mesma chave de colaborador e instante, mesmo se a marca for de outro tipo ou estiver retratada. `app/ponto/registro_batida.py:192` · `app/ponto/services/resposta_batida.py:17` · `app/api/views_core.py:679` · `app/api/views.py:690` · `app/templates/ponto/bater_ponto_v2.html:174` |
| **`ignorada_intervalo`, colisão com tipo oposto** | Ícone de aviso e “Entrada/Saida ja registrada as HH:MM. Aguarde um instante antes de bater de novo.” Tipo e hora são da marca oposta. A tentativa atual não é gravada. `app/ponto/registro_batida.py:213` · `app/api/views_core.py:664` · `app/api/views.py:675` · `app/templates/ponto/bater_ponto_v2.html:174` |
| **Replay da fila PWA** | Usa os mesmos quatro retornos, sem confirmação individual na tela. O replay manda `timestamp_dispositivo`, lê o JSON do 2xx e remove a pendência em todos esses casos, inclusive colisão. A API pode corrigir o tipo no envio tardio pelos marcos do dia. `app/static/pwa.js:143`, `:158`, `:182` · `app/api/views_core.py:497`, `:568` · `app/api/views.py:584` |

**Todos os quatro corpos 200 do POST trazem `tipo` e `mensagem`.** A confirmação indeterminada cobre JSON ilegível, status ausente ou desconhecido e mensagem ausente ou não textual. Um `ok` hipotético com mensagem textual e `tipo` ausente cairia no check laranja, pois só `E` seleciona verde. Ocorrência de algum desses corpos em produção [nao verificado]. O JSON curto só com `status` e `id` existe no POST da triagem HTML, por outro caminho. `app/api/views_core.py:525`, `:668`, `:792` · `app/api/views.py:541`, `:679`, `:803` · `app/ponto/services/resposta_batida.py:21` · `app/templates/ponto/bater_ponto_v2.html:162`, `:169` · `app/ponto/services/triagem_batida.py:665`

## 4–6. Texto, outras telas e HTML

- **FILA — acentos já faltavam na API da main e passaram a aparecer na tela.** Sucesso e repetição têm acentos e ocupam até 30 caracteres. O conflito tem até 75 e sai com `Saida`, `ja` e `as`. A sobreposição usa fonte de 19 px, padding de 24 px e permite quebra nos espaços. Cabe e dá tempo de ler em tela pequena [nao verificado]. O sucesso antigo perdeu o subtítulo redundante “Sua batida foi registrada com êxito” e ganhou a hora. A perda da negativa no conflito é o bloqueio acima. `app/api/views_core.py:531`, `:674`, `:798` · `app/templates/ponto/bater_ponto_v2.html:150` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:72`, `:122` · `app/core/tests/test_smoke_chromium.py:104`
- **FILA — diferenças entre clientes já existiam na main.** Offline v2 mostra tipo do toque, hora do aparelho e “salva no celular”. O replay atualiza o indicador da fila e não apresenta a frase devolvida. Os dois dashboards apontam para o mesmo v2, que estende `base.html`. A sonda injeta `base_app.html` sob esse nome para testar a segunda casca. A rota `/ponto/bater/` usa a triagem própria, que no sucesso mostra tipo, data e hora com segundos e nome. O backend identifica o APK e comenta o uso da disputa. A leitura de `status`, `tipo` e `mensagem` no cliente nativo e a frase que ele mostra [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:1`, `:376`, `:389` · `app/static/pwa.js:158`, `:184` · `app/templates/core/dashboard_colaborador.html:39` · `app/templates/core/dashboard_colaborador_v2.html:31` · `app/ponto/tests/test_camera_alternativa_previa.py:144` · `app/ponto/views.py:244`, `:365` · `app/templates/ponto/triagem/apto.html:14`, `:235` · `app/ponto/services/triagem_batida.py:754` · `app/api/views_core.py:428`
- **FILA — metadados da disputa já ficavam fora da confirmação online da main.** `ok` leva `aviso` e os campos da disputa. A sobreposição v2 usa só a mensagem da marca. O ramo de sucesso renderizado no servidor tem um campo separado para `aviso_do_dia`. `app/api/views_core.py:790` · `app/templates/ponto/bater_ponto_v2.html:42`, `:169`
- **6. Nenhum campo da resposta da batida chega a `innerHTML` no v2.** O `innerHTML` da sobreposição recebe o ícone montado com SVG fixo e uma escolha entre cores fixas. A mensagem 2xx e o `erro` HTTP chegam a `textContent`. Os demais `innerHTML` do v2 são de GPS e câmera, separados da resposta da batida. `app/templates/ponto/bater_ponto_v2.html:154`, `:157`, `:162`, `:167`, `:214`, `:243`, `:286`, `:372` · `app/templates/core/_dialogo.html:37`

## 7. RED, mutantes e cobertura anterior

**Os três testes falham na main pelos motivos esperados pela leitura do diff.** O teste de visual espera laranja e a main usava o `E` do toque. O teste de mensagem espera `Saída registrada às 08:03` e a main mostrava tipo do toque e subtítulo sem hora. O teste de avisos diverge só nas duas frases fixas. Os três casos de confirmação indeterminada passam na main. O recorte registra candidata verde e oito falhas na main, quatro por casca. A linha efetivamente disparada de cada falha [nao verificado], pois o recorte lista os casos sem os valores das asserções. `x_red.txt:2` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:132`, `:138`, `:143` · `app/templates/ponto/bater_ponto_v2.html:162`, `:169`

| Mutante, pela ordem dos patches entregues | Falha esperada pelo código e compatível com o recorte |
|---|---|
| **m01, m02** | Tipo do toque muda a cor, relógio local muda `08:03` para `08:00`. Duas falhas em cada, uma por casca. `x_red.txt:12` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:132`, `:138` |
| **m03, m04** | Frase fixa diverge do corpo, tags viram elementos. Quatro falhas em cada, nos dois avisos das duas cascas. `x_red.txt:18` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:98`, `:155` |
| **m05, m06** | `sucesso: true` dá check a quatro casos indevidos por casca. Retirar a frase indeterminada altera três casos por casca. Oito e seis falhas. `x_red.txt:28` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:98`, `:143` |
| **m07, m08, m09** | A sonda espera um POST, um timer de 3.000 ms e zero chamadas à fila. Cada mutante altera um desses valores. São 14 falhas por mutante, com `ok` exercitado nos dois testes de sucesso. O recorte é compatível com essa atribuição. Os valores de cada asserção [nao verificado]. `x_red.txt:44` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:40`, `:45`, `:64`, `:128`, `:132` |

- **FILA — lacuna criada pela troca de fixtures.** O teste antigo exercitava `ok` com `E` e sem mensagem, além dos dois avisos conhecidos sem mensagem. A candidata testa `ok` só com `S` e com mensagem. Assim, verde para `E` e o comportamento dos status conhecidos sem mensagem ficaram fora do smoke. Os corpos reais da API continuam completos. A guarda contra êxito indevido permanece pela combinação de ícone de aviso e texto exato. A execução da suíte inteira e a incidência em produção [nao verificado]. [Diff fornecido da obra] · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:92`, `:132`, `:155` · `app/api/views_core.py:525`, `:668`, `:792`

## 13/12 15:34 · sessao 2df8894dbf8c · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: he_c32 ainda quebra o espelho quando o par vem sem dia julgado | proximo: cruzar os 163 blocos com o delta c30→c32 | onde: app/ponto/services/espelho.py:241

Recebi o brief, o contrato e o patch c29→c30 até o meio de um hunk de teste. `x_vermelhos.txt` e `x_delta_c30_c32.patch` faltam no material recebido e na cópia. Assim, a distribuição dos 82 FAIL e 81 ERROR, a marca dos herdados da c29 e a lista nominal dos curados pela c32 ficam **[nao verificado]**. Os testes abaixo são os que consegui ligar ao código. A comparação foi somente leitura. **[nao verificado]** [nao verificado]

## Causas

| Causa | Origem, veredito e testes ligados | [nao verificado]
|---|---|
| **Base e pausa da base vão juntas** | **(c)** `do_dia` levanta `ValueError` quando recebe só um campo. Reproduzi com `480, None`. Para dia sem cauda, a chamada usa os dois `None` e conserva `minutos_trabalhados` e `pausa_min`. Para cauda, passa base e gozo da base, inclusive `0` confirmado. Exemplos de chamadas antigas estão em `test_s5b_regra_pontualidade.py:312`, `test_s5b_split_noturno_tem_um_dono.py:196`, `test_feriado_um_juiz.py:787`, `test_bob_b2_abono_feriado_guarda.py:227` e `test_v3_dobra_sem_noturna.py:44`. A base já tem a guarda. `app/ponto/calculador/regras.py:684`, `app/ponto/calculador/regras.py:723`, `app/ponto/calculador/alimentacao.py:600`, `07659dc8a/app/ponto/calculador/regras.py:680`. |
| **A sombra voltou à assinatura e aos insumos legados** | **(c), (d)** `intra_publicada` e `cadastro_x_realidade=` saíram das chamadas da sombra. Reproduzi o `TypeError` de `intra_publicada`. A chave `periodos_por_dia` também saiu de `segmentos_do_motor`. Exemplos em `app/ponto/tests/test_par_pelo_turno_p27.py:33`, `app/ponto/tests/test_par_pelo_turno_p27.py:62`, `app/ponto/tests/test_o271_pontualidade_no_comercial.py:234`, `app/ponto/tests/test_ramo2b_c2h_saida.py:198`, `app/ponto/tests/test_motor_partido_dia_do_turno.py:221` e `app/ponto/tests/test_ramo2b_c2u_escopo.py:55`. Para teste de transporte, alimentar a forma legada e conservar a asserção de efeito. Para teste que exigia da sombra a mesma publicação da lavra, conferir a lavra em `DiaPago` versão `motor` e a sombra por seu gabarito próprio. No par comum de 480 min, previsto 420, cadastro de pausa 60 e gozo 0, a sombra dá **intra 60 e HE 0**, pois `480 − (420 + 60) = 0`. `app/ponto/calculador/alimentacao.py:56`, `app/ponto/calculador/regras.py:177`, `app/ponto/calculador/regras.py:860`, `app/ponto/tests/test_par_pelo_turno_p27.py:52`, `app/ponto/services/fechamento.py:1493`, `app/ponto/services/fechamento.py:1558`. |
| **Seleção usa cobertura do dia para resolver a procedência do par** | **(a)** O adaptador grava `origem`, mas usa o dia para suprimir propostas e perguntas do Partido, e o mensal descarta por associação de chave. Em memória, com as duas respostas injetadas no adaptador real, uma resposta primária vazia deixou a segunda receita promover um par de **240 min**. Com um par primário no mesmo dia, a pergunta de uma saída órfã da segunda receita desapareceu. Isso demonstra a decisão por dia no adaptador. A ocorrência com as duas receitas reais fica **[nao verificado]**. Para D2/D4/P7/P9, escolher pela identidade do envelope, dos blocos e das propostas que lhe pertencem. O RED de 07:00–16:00 com pausa 12:00–13:00 dá **480** uma vez, inclusive com fragmento 08:00–10:00. Controles: **510** = 540−30, **675** = 720−45, **530** = 540−10. `app/ponto/adaptador_motor.py:27`, `app/ponto/adaptador_motor.py:104`, `app/ponto/adaptador_motor.py:138`, `app/ponto/adaptador_motor.py:146`, `app/ponto/motor_calculo_v2.py:2706`, `app/ponto/tests/test_par_pelo_turno_he_c30.py:242`, `app/ponto/tests/test_par_pelo_turno_he_c28.py:34`, `app/ponto/tests/test_par_pelo_turno_p18.py:19`, `app/ponto/tests/test_par_pelo_turno_p36.py:92`, `app/ponto/tests/test_par_pelo_turno_he_c22.py:136`. |
| **Empate e deduplicação antes do crédito** | **(a), com cura demonstrável na cópia.** A base compara com a última marca retida na ordem recebida. A c32 ordena por instante e identidade, e preserva a marca quando houve uma marca oposta estritamente entre ela e a anterior do mesmo tipo. Na função da cópia, passaram **720 permutações** do lote alternado de seis marcas e **64 sequências** sem empate comparadas com a regra legada. Os selos c31 cobrem também contato, eco, borda 2:59/3:00 e identidade transportada sem PK. O gabarito do contato 08:00–10:00 e 10:00–12:00 é **120 + 120 = 240, HE 0, nenhuma pergunta**, com os dois pares identificados. Isso localiza a família que a c32 trata. Quais desses nomes estavam vermelhos na inteira c30 é **[nao verificado]**. `07659dc8a/app/ponto/motor_calculo_v2.py:1000`, `app/ponto/motor_calculo_v2.py:1056`, `app/ponto/turnos.py:1222`, `app/ponto/tests/test_par_pelo_turno_he_c31.py:20`, `app/ponto/tests/test_par_pelo_turno_he_c31.py:48`, `app/ponto/tests/test_par_pelo_turno_he_c32.py:18`, `app/ponto/tests/test_par_pelo_turno_he_c29.py:218`. |
| **Dia desconhecido chega a um leitor que exige data** | **(a) na integração P8, (d) no sítio visual.** O motor publica `VereditoAusente` com `dia_turno=None`. `montar_dias` passa a anomalia a `datas_anomalia_janela`, que compara `date <= None`. Reproduzi esse `TypeError`. Voltar `espelho.py` à base conserva a quebra, pois o arquivo já coincide com ela. Para C30a, **08:00–09:00 = 60 min de geometria, zero atribuído a um dia**, com a linha e a lavra anterior preservadas. O aviso sem data precisa continuar visível como aviso mensal. O RED deve passar pelo espelho real e pela medição do TXT com outro colaborador apto. `app/ponto/motor_calculo_v2.py:2772`, `app/ponto/services/espelho.py:241`, `app/ponto/services/espelho.py:414`, `07659dc8a/app/ponto/services/espelho.py:241`, `app/ponto/services/fechamento.py:1193`, `app/ponto/tests/test_par_pelo_turno_he_c25.py:125`. |
| **Projeções voltaram à base, mas alguns testes ainda pedem a tela nova** | **(d)** O teste E9 exige `avisos_apuracao` e `dias=0` no retrato de `cadastro_zero`. `montar_linhas` voltou à projeção da base, com datas desconhecidas nulas. A prova do aviso mensal que barra o TXT está em `medir`, com outro colaborador apto. Na lista do teto ocorre outra dependência: `teto_na_lista.py` já coincide com a base, mas a fonte `pares_separados_pelo_teto` agora publica **pares fechados C9**. Restaurar o consumidor sozinho conserva a troca de população. `app/ponto/tests/test_par_pelo_turno_he_c28.py:182`, `app/folha/retrato_folha.py:1237`, `app/folha/porta_export.py:575`, `app/ponto/tests/test_par_pelo_turno_he_c30.py:289`, `app/ponto/services/teto_na_lista.py:68`, `app/ponto/turnos.py:204`, `07659dc8a/app/ponto/turnos.py:190`. |
| **A testemunha do TXT trata ausência como resposta financeira** | **(d), com requisito de pouso.** `he_acima_do_teto_por_dia` tenta data civil quando falta a chave julgada e troca base ausente ou ambígua pelo trabalhado. Isso altera a evidência que sustenta o carimbo. O filtro de novembro já marca C9, HE agrupada, feriado e outras famílias como sem medição. A cura é manter o fluxo de recusa e consumir somente o dia e a base publicados. Ausência sobe como `NAO MEDIDO`. Zero publicado continua zero. `app/folha/porta_export.py:346`, `app/folha/porta_export.py:353`, `app/folha/porta_export.py:395`, `app/folha/porta_export.py:659`, `app/ponto/services/dia_pago.py:123`, `app/ponto/tests/test_par_pelo_turno_he_c30.py:300`. |
| **O detector estrutural pode falhar por mudança de forma** | **(e)** `_gap` segue aliases de `_prev_dj` e lança `LookupError` quando detecta uma herança que a forma reconhecida não explica. Esse erro é do instrumento. A lei de C39 verifica outra coisa: **05:15−23:30 = 345** pela saída julgada, **05:15−23:00 = 375** pela saída financeira. O correspondente RED de negócio exige que C permaneça em D. A presença de um `LookupError` entre os 163 é **[nao verificado]**. `app/core/medida_turno_do_par.py:296`, `app/core/medida_turno_do_par.py:325`, `app/core/tests/test_medida_turno_do_par.py:760`, `app/ponto/motor_calculo_v2.py:2782`, `app/ponto/motor_calculo_v2.py:2842`, `app/ponto/tests/test_par_pelo_turno_he_c29.py:135`. |

**Gabaritos de dinheiro a preservar antes de mudar teste (b).** No C23, das 07:30 às 19:00 são 690 min brutos. Tirando a pausa de 60, **T630 = B360 + ponta270**. Sem decisão ou com `não`, **HE0/BH630**. Com `sim`, **HE100 630/BH0**. Uma expectativa de pagar só 270 com `sim` contraria D6(c). No C37, 20:00–00:00 e 01:00–05:00 dão dois pares de 240, com previsto de 120. **Outubro: 2×(240−120) = 240. Novembro: 240+240−120 = 360**, sendo 120 HE50 e 240 HE100 na fixture. No P11, 19:00–04:30 e 05:30–07:00 dão **T660 e noturno de relógio 390** em blocos separados. Com o mesmo relógio numa jornada única com pausa, dão **noturno 480 = 390+90**. A atribuição de expectativas contrárias a blocos específicos da inteira fica **[nao verificado]**. `app/ponto/tests/test_par_pelo_turno_he_c23.py:122`, `app/ponto/tests/test_par_pelo_turno_he_c23.py:229`, `app/ponto/tests/test_he_12x36_por_jornada.py:52`, `app/ponto/tests/test_he_12x36_por_jornada.py:59`, `app/ponto/tests/test_par_pelo_turno_he_c29.py:186`.

## Chamadores de produção recenseados

- **`do_dia`, `rubricas_por_dia`, `periodos_por_dia`.** A chamada direta de produção a `regras.do_dia` que encontrei é `alimentacao.py:600`, que passa o par base/pausa junto. Os dois chamadores de `rubricas_por_dia` já passam `batidas_locais`: `fechamento.py:1533` e `diff_calculador.py:416`. O produtor dos insumos é chamado por `alimentacao.py:331`. A chave removida `periodos_por_dia` e os kwargs retirados aparecem nos testes acima. A chamada de pontualidade em `periodo.py:481` e a chamada interna em `regras.py:963` já usam a assinatura atual. Nessas trocas, nenhum chamador direto de produção ficou com a forma antiga no censo estático. `app/ponto/calculador/alimentacao.py:331`, `app/ponto/calculador/alimentacao.py:600`, `app/ponto/services/fechamento.py:1533`, `app/ponto/management/commands/diff_calculador.py:416`, `app/ponto/calculador/periodo.py:481`, `app/ponto/calculador/regras.py:963`.
- **Chave `instante_batida`.** A Zona 5 é o consumidor financeiro direto localizado. Passa `cadastro_x_realidade=` a `_match_marcos` e indexa `['instante_batida']` para achar o período do marco. Restaurar `escala/utils.py` inteiro à base deixa o kwarg sem entrada e derruba essa leitura. Os demais chamadores de `_match_marcos` usam a forma legada e dispensam essa chave. `app/ponto/motor_calculo_v2.py:3501`, `app/ponto/motor_calculo_v2.py:3510`, `app/escala/utils.py:443`, `app/escala/utils.py:620`, `app/escala/utils.py:826`, `app/escala/utils.py:1806`, `app/escala/utils.py:1857`, `app/ponto/tests/test_par_pelo_turno_he_c30.py:414`.
- **Versão de HE.** A fábrica CCT injeta o resolvedor nos dois ramos e o vigia o fornece à fábrica direta. `selecao_periodo.py` usa a fábrica para geometria. O RED distingue essa exceção do mensal sem versão, que pode levantar `RuntimeError` com dois pares e previsto. A retirada do override `versao_he=` do fechamento acompanha a volta da pauta à forma da base. `app/core/regua_cct.py:435`, `app/core/regua_cct.py:462`, `app/core/regua_cct.py:484`, `app/ponto/management/commands/vigiar_motor_autoridade.py:58`, `app/ponto/selecao_periodo.py:37`, `app/ponto/motor_calculo_v2.py:3327`, `app/ponto/tests/test_he_12x36_por_jornada.py:215`, `app/ponto/tests/test_he_12x36_por_jornada.py:273`.
- **Consumidores que precisam de correção.** O teto financeiro tem o fallback de dia e base em `app/folha/porta_export.py:346`. O espelho envia dia nulo à comparação em `app/ponto/services/espelho.py:414`. O retrato de pendências consome esse espelho e pula o colaborador quando a leitura falha em `app/ponto/services/he_pendente_lavrado.py:84` e `app/ponto/services/he_pendente_lavrado.py:145`. A lista do teto consome o significado trocado em `app/ponto/services/teto_na_lista.py:68`. Nenhum desses defeitos pede um default novo para acomodar dublê. `app/ponto/services/dia_pago.py:123`, `app/ponto/motor_calculo_v2.py:2772`.

## Curas em ordem

1. **`adaptador_motor.py::periodos_de_turnos` e `motor_calculo_v2.py::calcular_mes`** — Resolver por identidade e procedência. REDs: envelope C9 repetido com bloco, envelope 07–16 com fragmento 08–10, fragmento 345 substituído por 480, dois blocos legítimos e órfã de mesmo dia que conserva a pergunta. Isso elimina correções de financeiro e de contador feitas para compensar uma escolha de par errada. Manter os controles de ordem da c31/c32. `app/ponto/adaptador_motor.py:104`, `app/ponto/motor_calculo_v2.py:2706`, `app/ponto/tests/test_par_pelo_turno_he_c28.py:34`, `app/ponto/tests/test_par_pelo_turno_he_c30.py:242`, `app/ponto/tests/test_par_pelo_turno_he_c29.py:52`.
2. **`services/espelho.py::montar_dias` e `datas_anomalia_janela`** — Comparar apenas dias conhecidos e transportar o aviso sem data ao nível mensal. RED: C30a com par de 60 min e sem data, espelho que responde, fechamento que preserva a lavra, outro colaborador apto no TXT. Isso elimina a quebra anterior à classificação e deixa `medir` exercer a recusa pelo motivo correto. `app/ponto/services/espelho.py:241`, `app/ponto/services/espelho.py:414`, `app/ponto/services/fechamento.py:1193`, `app/ponto/tests/test_par_pelo_turno_he_c25.py:125`, `app/ponto/tests/test_par_pelo_turno_he_c30.py:289`.
3. **`folha/porta_export.py::medir` e `he_acima_do_teto_por_dia`** — Consumir a publicação e declarar ausência. RED: mapa presente sem chave, base confirmada em zero, caso sem medição acompanhado de outro apto e carimbo verde legado. Manter o controle das três entradas: recusa antes do `create`, antes de qualquer `NOVO` nos dois modos, e rollback de aprovação e trilha no POST. Essa cura elimina o motivo de completar à força dublês de teto na produção. `app/folha/porta_export.py:346`, `app/folha/porta_export.py:1482`, `app/folha/models.py:179`, `app/folha/management/commands/regerar_txt_dominio.py:138`, `app/folha/management/commands/regerar_txt_dominio.py:156`, `app/folha/views.py:151`, `app/ponto/tests/test_par_pelo_turno_he_c30.py:70`, `app/ponto/tests/test_par_pelo_turno_he_c30.py:110`, `app/ponto/tests/test_par_pelo_turno_he_c30.py:224`.
4. **`escala/utils.py::_match_marcos` e Zona 5 do Partido** — Conservar o instante exato usado pelo atraso. Podar o transporte visual junto com seus leitores e testes. RED: 09–12 e 13–17 com entrada prevista 08, **T180+240, atraso 60+0**, iguais isolado e em lote. Isso impede que um retorno integral da grade à base derrube a pontualidade. `app/escala/utils.py:620`, `app/ponto/motor_calculo_v2.py:3501`, `app/ponto/tests/test_par_pelo_turno_he_c30.py:414`.
5. **Testes da sombra e `core/medida_turno_do_par.py::_gap`** — Corrigir assinaturas e fixtures depois de fechar as entradas acima. Manter asserções de dinheiro na lavra `motor`, comparar a sombra por rubrica em 10 e 11 e preservar a distinção entre falha técnica propagada e `RecusaDeProcedencia`. Ajustar o detector só para uma forma de herança cuja regra esteja coberta pelo C39. O RED do instrumento é um alias de `_prev_dj` que deve ser detectado. Isso elimina o incentivo a restaurar projeções ou inventar defaults para fazer testes verdes. `app/ponto/tests/test_par_pelo_turno_he_c30.py:343`, `app/ponto/tests/test_feriado_um_juiz.py:607`, `app/ponto/services/fechamento.py:1561`, `app/core/medida_turno_do_par.py:338`, `app/core/tests/test_medida_turno_do_par.py:760`.

**O que a c32 já cura.** A correção verificável é a deduplicação do motor nos casos de contato, alternância e ordem descritos acima. Comparei os blobs do trecho fornecido do patch: `adaptador_motor.py`, `calculador/alimentacao.py`, `calculador/periodo.py`, `calculador/regras.py`, `folha/porta_export.py` e `services/fechamento.py` coincidem com os blobs de saída da c30. Assim, a c32 conserva a forma da c30 nesses sítios, inclusive a seleção por cobertura do dia e a guarda base/pausa. A lista exata de vermelhos eliminados pelo delta fica **[nao verificado]**. `app/ponto/motor_calculo_v2.py:1056`, `app/ponto/tests/test_par_pelo_turno_he_c32.py:18`, `app/ponto/adaptador_motor.py:146`, `app/ponto/calculador/regras.py:723`, `app/folha/porta_export.py:346`.

**Escopo.** Sim, há superfície além da partição e da lavra. O bloqueio de pouso em novembro faz parte do contrato e sustenta as mudanças em `folha/models.py`, `folha/views.py` e `regerar_txt_dominio.py`. Podem sair a projeção por dia do retrato, a projeção de relógio riscado e a atribuição de causas da pauta. Retrato, PDF, pauta, régua de defesa, espelho e lista do teto já coincidem com a base como arquivos. A lista ainda requer o acerto do significado na fonte. A sombra de `alimentacao.py` e `diff_calculador.py` também coincide com a base. Em `regras.py`, preservar `particionar_ft` e `_noturna_da_dobra_cheia`; em `escala/utils.py`, preservar a entrada que a Zona 5 usa. Em `turnos.py`, os trechos que reatribuem dia ou refazem o fecho posicional devem ficar condicionados aos casos C09/C11/C12/C36, com prova por hunk **[nao verificado]**. `app/folha/models.py:179`, `app/folha/views.py:151`, `app/folha/management/commands/regerar_txt_dominio.py:84`, `app/folha/retrato_folha.py:1237`, `app/ponto/services/teto_na_lista.py:68`, `app/ponto/calculador/regras.py:391`, `app/ponto/calculador/regras.py:400`, `app/ponto/motor_calculo_v2.py:3501`, `app/ponto/turnos.py:1513`.

**Efeito provado.** Há **perda de visibilidade** reproduzida no espelho para o dia sem veredito. O retrato de pendências pode omitir o colaborador nesse caminho, enquanto o fechamento tem uma saída própria que conserva a lavra e grava o aviso. Há também uma **proposta de 240 min promovida no adaptador** no ensaio injetado. Pagamento efetivamente errado, TXT efetivamente emitido sem medição e perda de `DiaPago` gravado ficam **[nao verificado]**. `app/ponto/services/espelho.py:241`, `app/ponto/services/he_pendente_lavrado.py:145`, `app/ponto/services/fechamento.py:1193`, `app/ponto/adaptador_motor.py:150`, `app/folha/porta_export.py:1489`.

## 13/12 15:33 · sessao e255470a0a85 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: verde | proximo: abrir os construtores de LEIS e MAPA | onde: app/docs/LEIS.md:212 e bin/gerar_mapa_juizes.py:66

- **LEIS fecha.** O construtor tem os dois blocos em `app/docs/LEIS.md:212` e `app/docs/LEIS.md:398`. A publicação entra por `bin/relato.sh:232`. Complete as referências de leitura com a tabela em `app/folha/tests/_inventario_bateria.py:55`, a chamada do gerador em `bin/gerar_inventario.py:230` e a leitura das nascentes pelo censo em `app/folha/tests/_inventario_c3_mutantes.py:132`. São detalhes que não mudam o brief.
- **MAPA fecha.** `bin/raspar_publico.py:40` grava a cópia pública encaminhada por `bin/relato.sh:234`. A gravação do mapa-fonte está em `bin/gerar_mapa_juizes.py:66`. Complete as referências com a leitura e a comparação do mutante em `app/ponto/tests/par_relampago_mutantes.py:432` e `app/ponto/tests/par_relampago_mutantes.py:433`, as checagens do selo em `bin/tests/test_mapa_juizes.sh:56` e `bin/tests/test_mapa_juizes.sh:61` e as leituras de chaves ou contagens em `bin/gerar_mapa_juizes.py:19`, `bin/gerar_mapa_juizes.py:62`, `app/core/management/commands/gerar_diagrama.py:347` e `app/ponto/tests/test_juiz_classificar_posicao_nasce.py:46`. Nenhuma muda o brief.
- **Outros detalhes sem efeito nas decisões.** Publicação dos dois em `bin/relato.sh:246`, `bin/relato.sh:261`, `bin/relato.sh:262` e `bin/hasner-relato.service:15`. Anexos em `bin/disjuntor.py:2995`, `bin/tests/test_disjuntor.sh:630`, `bin/disjuntor.py:4764` e `bin/codex_pergunta.sh:880`. A lista dos 11 selos citados em `app/docs/RELATO.md:4372` fica [nao verificado].

## 13/12 15:31 · sessao d2448a879627 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir (g) e provar pelo menos 1 elegível em seco sob a unidade | onde: x_texto_corrigido.txt:8

**Antes do construtor.** O (e) fecha a restauração indevida. A baixa nova exige cópia íntegra e SHA na lista já publicada. `.rm.lista.<sha>` só entra na contagem. O (g) fecha a dispensa sem prova. Um único PID vivo ilegível fora da exceção de contêiner zera a via nova naquela passada. O veto por processo de outro usuário já foi registrado. Que ele persista em toda passada e que as 98 candidatas sobrevivam à guarda nova estão [nao verificado]. `x_texto_corrigido.txt:6–8`, `bin/hasner-relato.service:7–15`, `x_proximos.txt:3`, `x_medida.txt:5–13`

A menor mudança segura é aplicar o veto **por cópia**. Para cada PID opaco, exigir leitura conclusiva de `/proc` ou prova positiva de que ele não alcança a cópia, inclusive para PID do host. Sem prova, a cópia fica. Usar a mesma prova no seco e na reconferência antes de apagar. Sem uma candidata aprovada sob a unidade, `remove > 0` segue [nao verificado]. `x_aval_literal.txt:1`, `x_texto_corrigido.txt:8`, `bin/retencao_disco.py:301–325`

**Escopo e autoria.** Certos. Codex no produtor e no selo novo fora da lista fechada, com Opus final e `APROVA-DIFF`. Opus na skill e no selo da ORIGEM após a PUBLICADOR. As 81 `wt-*` ficam fora desta conferência. `x_texto_corrigido.txt:3–4`, `x_texto_corrigido.txt:9`, `bin/codex_pergunta.sh:293–302`

**No diff.** Conferir o destino efetivo do push, a separação dos dois nomes de resto e o selo antigo inteiro com `ws_obra` ativo. Resultados [nao verificado]. `bin/relato.sh:243–262`, `x_texto_corrigido.txt:6`, `bin/tests/test_disco_estado.sh:707`

## 13/12 15:31 · sessao 49ceeb3e6d59 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar os censos de LEIS e MAPA | onde: x_brief_leis.md:10; x_brief_mapa.md:22

**Antes de abrir**

- **Âncora pode abrir.** São os oito do dossiê e do aval. Sete são testes ou auxiliares e o oitavo é a ferramenta do inventário, `bin/gerar_inventario.py`, fora de `app/`. O censo cobre os leitores do seletor, a fixture que o reescreve e o fluxo de publicação. `x_aval_literal.txt:1` · `x_brief_ancora.md:5` · `app/folha/tests/_inventario_c3_mutantes.py:115` · `bin/tests/test_grade_fonte_em_dados.py:869` · `bin/tests/test_grade_fonte_em_dados.py:873` · `bin/relato.sh:175` · `bin/tests/test_grade_publicada.py:781`
- **LEIS bloqueia pelo censo.** Faltam o censo de etiquetas como leitor, a fixture que lê e escreve em memória, o construtor como escritor dos dois blocos e a publicação. A referência a `relato.sh:178` é do inventário. Para LEIS, o fluxo começa em `:232`. `app/folha/tests/_inventario_c3_mutantes.py:100` · `bin/tests/test_grade_fonte_em_dados.py:772` · `app/docs/LEIS.md:212` · `app/docs/LEIS.md:398` · `bin/relato.sh:232` · `bin/raspar_publico.py:28` · `bin/raspar_publico.py:40` · `bin/tests/test_publicacao_sem_nome.sh:71`
- **MAPA bloqueia pelo censo.** O raspador está listado como leitor, mas falta sua escrita da cópia pública. Na cópia, nenhum leitor de produção compara o motivo. O gerador o renderiza, o diagrama lê chaves e contagens e o contrato de batida exige motivo preenchido. As comparações da frase estão na guarda e no mutante. `x_brief_mapa.md:22` · `bin/raspar_publico.py:40` · `bin/gerar_mapa_juizes.py:51` · `app/core/management/commands/gerar_diagrama.py:782` · `app/ponto/tests/test_contract_juiz_batida.py:204` · `app/ponto/tests/test_guardas_par_relampago.py:39` · `app/ponto/tests/par_relampago_mutantes.py:433`

**Detalhes do diff**

- **LEIS cabe no aval.** A leitura literal confirmou 138 IDs ausentes. As decisões acrescentam entradas ao índice sem criar, renumerar ou alterar lei. O corte do dono do dia vai para ATO pelo D2, pois fixa também a unidade da classificação e a L-099 cobre o destino por categoria. `x_aval_literal.txt:1` · `x_brief_leis.md:21` · `x_brief_leis.md:22` · `bin/tests/test_leis_indice.sh:25` · `app/docs/CORTES.json:2198` · `app/docs/LEIS.md:124`
- **MAPA pode ser regenerado pelo D1.** Capturei em memória a saída do gerador intacto com o motivo do D2. Passaram as checagens de `test_mapa_juizes`, e a frase da guarda apareceu uma vez, como exige o mutante. `bin/gerar_mapa_juizes.py:66` · `bin/tests/test_mapa_juizes.sh:45` · `bin/tests/test_mapa_juizes.sh:55` · `app/docs/MAPA-JUIZES.md:27` · `app/ponto/tests/test_guardas_par_relampago.py:39` · `app/ponto/tests/par_relampago_mutantes.py:433`
- **As três listas de escrita são disjuntas e o desenho cabe nos arquivos autorizados de `app/`.** A âncora lê a tabela de `LEIS.md`, enquanto LEIS escreve no índice. Fechados os dois censos, os diffs podem andar juntos. O verde da migração das 65 etiquetas, do índice implementado e dos três selos na `main` fica [nao verificado]. `x_brief_ancora.md:5` · `x_brief_leis.md:5` · `x_brief_mapa.md:5` · `app/folha/tests/_inventario_bateria.py:55` · `app/docs/LEIS.md:212`

## 13/12 15:29 · sessao fa6c602d92fd · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: verde 0 | proximo: certificação pelo Code e revisão pelo Opus | onde: app/chamados/tests/test_contract_leitores_vitalidade.py:369

- **RED na base `ccf3f57`.** O O20 encontrou 1 contrato com leitura crua para um teto de 0 e apontou `test_contract_leitores_vitalidade.py`. [app/core/tests/test_o20_contrato_julga_codigo.py:204](/home/ronald/wt-codex-saida-noturna-no-dia-certo-144421/app/core/tests/test_o20_contrato_julga_codigo.py:204)
- **Verde após a cura.** O caso passou a carregar o fonte com `codigo_de`, manteve o predicado `p.materializada_em is None` e a mensagem esperada do selo real. A nova asserção falhou quando retirei a âncora em memória. O censo voltou a 0 e os 7 testes locais passaram sem banco, com `unittest.TestCase` no lugar de `django.test.SimpleTestCase`. Só o arquivo autorizado mudou. [app/chamados/tests/test_contract_leitores_vitalidade.py:369](/home/ronald/wt-codex-saida-noturna-no-dia-certo-144421/app/chamados/tests/test_contract_leitores_vitalidade.py:369) [nao verificado]
- **Mutante 03 morto.** Recoloquei em memória a dispensa de `_fechar_disputa_se_quitada` na `ALLOWLIST`. O selo deixou de acusar o predicado plantado, e o caso falhou com `AssertionError: AssertionError not raised`. [app/chamados/tests/test_contract_leitores_vitalidade.py:381](/home/ronald/wt-codex-saida-noturna-no-dia-certo-144421/app/chamados/tests/test_contract_leitores_vitalidade.py:381)

Suite completa no Django, certificação pelo Code e revisão pelo Opus [nao verificado]. [nao verificado]

## 13/12 15:28 · sessao fdd4718d01c8 · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 3 | proximo: fechar os três censos e pedir ! para regenerar o mapa | onde: .claude/skills/fila-e-dossie/SKILL.md:34

**Antes de abrir**

- **Âncora.** Os oito batem com o dossiê. Todos são testes ou ferramentas do inventário. `bin/gerar_inventario.py` é ferramenta também chamada pela publicação. Faltam no censo o parser, a fixture que lê e reescreve etiquetas em memória, o mutante que suprime uma etiqueta e os consumidores da emissão. `x_aval_literal.txt:1`, `x_brief_ancora.md:5`, `app/folha/tests/_inventario_bateria.py:28`, `bin/tests/test_grade_fonte_em_dados.py:733`, `bin/tests/test_grade_fonte_em_dados.py:873`, `app/folha/tests/_inventario_c3_mutantes.py:116`, `bin/relato.sh:175`, `bin/tests/test_grade_publicada.py:932`
- **Leis.** O aval já cobre o índice. Faltam o censo de etiquetas como leitor, a fixture como leitora e escritora em memória, o construtor como escritor dos dois blocos e o fluxo até o selo da cópia pública. A lista completa dos 11 selos citados no RELATO está [nao verificado]. `x_aval_literal.txt:1`, `app/folha/tests/_inventario_c3_mutantes.py:100`, `bin/tests/test_grade_fonte_em_dados.py:772`, `app/docs/LEIS.md:212`, `app/docs/LEIS.md:398`, `bin/relato.sh:232`, `bin/raspar_publico.py:40`, `bin/tests/test_publicacao_sem_nome.sh:71`, `app/docs/RELATO.md:4372`
- **Mapa.** Falta classificar o gerador como leitor do motivo e escritor do Markdown, incluir o teste de contrato que exige motivo preenchido, o mutante como escritor em memória e a cadeia de publicação. Na cópia, nenhum leitor de produção compara a redação para decidir comportamento. O gerador reproduz o texto, o diagrama usa chaves e contagens e as cobranças literais estão nos testes. Reproduzi o RED pela referência ausente a `dia_aberto_descontada_a_sobra`: o selo exige o Markdown gravado. A L-002 fundamenta a projeção. A escrita desse arquivo fica fora do aval e pede `!` do Ronald. `bin/gerar_mapa_juizes.py:51`, `bin/gerar_mapa_juizes.py:66`, `app/core/management/commands/gerar_diagrama.py:753`, `app/core/management/commands/gerar_diagrama.py:781`, `app/ponto/tests/test_contract_juiz_batida.py:196`, `app/ponto/tests/test_guardas_par_relampago.py:37`, `app/ponto/tests/par_relampago_mutantes.py:367`, `app/ponto/tests/par_relampago_mutantes.py:408`, `bin/relato.sh:234`, `bin/raspar_publico.py:40`, `bin/tests/test_publicacao_sem_nome.sh:71`, `bin/tests/test_mapa_juizes.sh:45`, `app/core/juizes.py:221`, `app/docs/LEIS.md:60`, `x_aval_literal.txt:1`

**Detalhes do diff.** O brief de leis cabe no aval: indexa cortes já escritos, com ATO quando a lei cobre só parte do corte. Nenhuma decisão cria, renumera ou altera lei. A leitura literal ainda aponta 138 IDs na base. Inventário e leis têm caminho para verde sem outro arquivo de `app/`. O verde após os diffs está [nao verificado]. `x_brief_leis.md:21`, `x_brief_leis.md:22`, `app/docs/LEIS.md:124`, `app/docs/CORTES.json:2198`, `bin/tests/test_leis_indice.sh:25`, `bin/tests/test_inventario_gerador.sh:6`, `x_brief_ancora.md:5`

Depois de liberar cada abertura, os diffs podem andar em paralelo em cópias próprias. As listas de arquivos a editar são disjuntas, a âncora lê `LEIS.md` e os três briefs pedem `app/r.md`. Colham cada relatório na sua cópia, fora do diff. `x_brief_ancora.md:5`, `x_brief_ancora.md:29`, `x_brief_leis.md:5`, `x_brief_leis.md:32`, `x_brief_mapa.md:5`, `x_brief_mapa.md:26`, `app/folha/tests/_inventario_bateria.py:51`, `x_aval_literal.txt:1`

## 13/12 15:26 · sessao 394c05972592 · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: reconferir a redução antes do construtor | onde: x_texto_corrigido.txt:6, :8

1. **Reduzir escopo.** A PARADA 3(c) dispara pelo mesmo arquivo com 2 bloqueios em ambas as conferências. A MENOS-E-MAIS favorece reaproveitar a baixa do produtor para cópias íntegras listadas e deixar os restos dessa via só em contagem. O construtor espera reconferência verde. `CLAUDE.md:175–179`, `CLAUDE.md:211–226`, `app/docs/CORTES.md:636`, `x_conferencia_3.md:1`, `x_conferencia_4.md:1`

2. **A retenção não tem visibilidade integral.** A unidade declarada é de usuário. A guarda atual lê `cwd` e `fd` acessíveis e omite `maps`. A dispensa mínima reaproveitável é para PID confirmado por `docker top`, com isolamento comprovado e montagens inspecionadas sem sobreposição com a cópia em nenhum sentido. Nome de daemon no `argv` sozinho é insuficiente. A sonda das 98 cópias não testa essa condição. `remove > 0` com a guarda nova está [nao verificado]. `bin/hasner-relato.service:7–15`, `bin/retencao_disco.py:111–131`, `bin/retencao_disco.py:293–298`, `x_ato_maquina.txt:54–67`, `x_medida.txt:5–13`, `x_aval_literal.txt:1`

3. **Reusar o produtor e sua trava.** A sessão publica a lista. O ato existente aceita nomes de worktrees do seco e exige registro. Chamá-lo com os SHAs não atende ao escopo em `bin/retencao_disco.py` nem produz o `codex_ws remove` exigido. `CLAUDE.md:31–32`, `app/docs/BACKLOG.md:3337–3338`, `x_ato_maquina.txt:10–16`, `x_ato_maquina.txt:69–79`, `bin/retencao_disco.py:535–538`, `bin/retencao_disco.py:613–625`, `x_aval_literal.txt:1`

**Texto para substituir**

**(e)** Em `codex_ws`, só dispensar a guarda de obra em 48 h para cópia íntegra igual ao Git cujo SHA inteiro conste em `- HH:MM LISTA-CODEX-WS:` no blob `RELATO.md` do commit confirmado no destino efetivo do push. Lista ausente, ilegível ou arquivada pela L-109 veta até republicação. Usar `.rm.lista.<sha>` para a baixa pela lista. Sobras dessa via só entram na contagem, sem concluir ou restaurar. A regra antiga mantém `.rm.<sha>`. `bin/relato.sh:23`, `bin/relato.sh:243–262`, `app/docs/LEIS.md:137`, `bin/retencao_disco.py:80–81`, `bin/retencao_disco.py:220–235`, `bin/retencao_disco.py:301–325`, `bin/codex_pergunta.sh:860–866`

**(f)** O seco mostra SHA e bytes por item. A sessão põe a lista no RELATO e a publica. Só uma passada posterior aplica. Registrar `codex_ws remove`, `df` antes e depois e conferir `/` abaixo de 75% no ESTADO. `x_aval_1318.txt:1`, `x_aval_literal.txt:1`, `bin/relato.sh:48–50`, `bin/relato.sh:262`, `bin/retencao_disco.py:554–568`, `bin/retencao_disco.py:584–587`

**(g)** Manter as demais guardas. No plano e imediatamente antes de apagar pela lista, uso em `argv`, `cwd`, `fd` ou `maps` veta a cópia, inclusive sob o nome temporário. PID vivo com leitura inconclusiva veta toda baixa pela lista na passada. Dispensar apenas PID confirmado de contêiner com isolamento e montagens sem acesso à cópia comprovados. `bin/retencao_disco.py:223–235`, `bin/retencao_disco.py:293–325`, `x_ato_maquina.txt:42–67`, `x_conferencia_4.md:6`

A janela de leitura de `bin/retencao_disco.py:184–329` excedeu o limite pedido.

_3005 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
