# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 18:38** · publicado em **23/12/2026 18:39** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 18:38 · sessao 551f9e8eb9e9 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 6 | proximo: encerrar pelo teto do desenho avalizado | onde: bin/tests/test_tentativa.sh:254

## Bloqueios

**B1 — Teto excedido.** A cópia tem 200 linhas em `bin/tentativa.py` e 254 em `bin/tests/test_tentativa.sh`. Mesmo contando apenas os dois arquivos novos, ultrapassa o teto. O primeiro aval aceita expressamente o teto e a condição de encerramento. O segundo autoriza a dispensa na bateria, sem alterar expressamente o tamanho permitido. Prevalece a condição de encerramento do desenho. `x_2_desenho.md:231-235`, `x_3_avais.txt:1-2`, `CLAUDE.md:196`.

**B2 — Verde sem prova da identidade do escritor.** O verbo público `fechou` aceita uma tentativa e grava os quatro valores recebidos do ambiente. Nada vincula o `INVOCATION_ID` à unidade daquela tentativa. Uma tentativa que tenha somente `abriu` pode receber um fechamento originado de outra invocação bem-sucedida. `estado` aceitará esse par como verde, inclusive com a unidade inexistente. A sequência decorre das portas expostas pelo próprio código. Execução dessa sequência na VM [nao verificado]. `bin/tentativa.py:72-87,98-106,180-190`.

**B3 — Dúvida de verde após interrupção com descendente vivo.** C2 e C3 interrompem o processo principal enquanto está vivo. C9 deixa o principal sair com zero e espera o teto atingir o descendente. Falta a combinação em que o principal já saiu com zero e alguém interrompe o descendente antes do teto. Se o systemd entregar `success/exited/0`, a tentativa será verde. O comportamento dessa combinação na VM é [nao verificado]. O desenho exige que a interrupção seja distinguida do término bem-sucedido. `bin/tests/test_tentativa.sh:165-178,208-212`, `bin/tentativa.py:72-74,141-142`, `CLAUDE.md:172`.

**B4 — Campo com dois significados.** Para a volta, código 71 significa infraestrutura, 3 significa suíte não executada e 2 significa uso. Para `estado`, os três fechamentos são `vermelho`. O próprio `lanca` preserva esses códigos, enquanto `estado` devolve 1. Há duas interpretações do mesmo encerramento, inclusive para uma chamada da volta com argumentos inválidos. `bin/volta_intermediaria.sh:10-14,35-38,90-104`, `bin/tentativa.py:90-120,147-152`.

**B5 — Pronto pendente.** As provas fornecidas cobrem os ensaios do registro. Falta a semana de utilização de uma porta exigida pelo desenho e pelo primeiro aval. A inteira da árvore também está [nao verificado]. O PRINCÍPIO exige o pronto da fatia e a suíte verde antes do pouso. `x_4_provas.txt:1`, `x_2_desenho.md:235`, `x_3_avais.txt:1`, `CLAUDE.md:165-177`. [nao verificado]

## 1. Escritores, leitores e significados

| Campo | Escritor e significado | Leitor e suposição |
|---|---|---|
| `evento` | `grava`, com tipo escolhido por `lanca` ou `fechou`. | `le` exige esquema correspondente e ordem abertura–fechamento. `bin/tentativa.py:19-21,31-33,50-70`. |
| `tentativa` | `lanca`, passo, hora local e oito caracteres aleatórios. O gancho recebe o mesmo identificador. | `le` agrupa por igualdade e `estado` consulta a unidade derivada dele. `bin/tentativa.py:66-79,99-104,126-136`. |
| `obra`, `passo`, `tipo` | Declarações do chamador, com validação de rótulos e tipo fechado. | `le` verifica campos textuais. `estado` apresenta as declarações. `bin/tentativa.py:55-57,119,129-130,174-176`. |
| `arvore`, `recurso` | Declarações do chamador ou `nao declarado`. | Nenhuma conferência da árvore executada ou do recurso efetivamente utilizado. `bin/tentativa.py:129-130,178-179,188-189`. |
| `evidencia` | Caminho construído pelo supervisor. | `estado` apresenta o caminho. A saída da unidade é direcionada a ele. `bin/tentativa.py:119,127-130,143`. |
| `teto` | Inteiro positivo declarado em segundos. | Aplicado em `RuntimeMaxSec` e validado como inteiro positivo na leitura. `bin/tentativa.py:58-59,142,163-167`. |
| `hora` | Relógio civil do escritor antes da gravação. | Texto não vazio. Nenhuma comparação cronológica ou cálculo de duração. `bin/tentativa.py:31-39,55-57`. |
| `invocacao` | Ambiente `INVOCATION_ID` do fechamento. | Texto não vazio, apresentado ao leitor. Nenhuma vinculação à unidade. `bin/tentativa.py:55-57,82-87,119`. |
| `resultado`, `forma`, `codigo` | Ambiente `SERVICE_RESULT`, `EXIT_CODE`, `EXIT_STATUS`. | `verde` exige simultaneamente sucesso, saída normal e zero inteiro. `codigo_saida` preserva códigos normais de 1 a 255. `bin/tentativa.py:72-95`. |

Os testes são leitores adicionais do par de eventos, da evidência e dos três campos crus. `bin/tests/test_tentativa.sh:44-80,150-164`.

| Estado | Condição adotada por `estado` |
|---|---|
| `verde` | Um fechamento íntegro com `success/exited/0`. | [nao verificado]
| `sem fim` | Registro considerado não íntegro, ou abertura sem fechamento e sem unidade considerada viva. |
| `sem vez` | Fechamento cujo código recuperado é 75. |
| `vermelho` | Outro fechamento existente. |
| `desconhecida` | Ausência de abertura e fechamento. |
| `rodando` | Abertura sem fechamento e unidade carregada em um dos cinco estados ativos admitidos. |

Fonte de todos os estados e de seu retorno, zero exclusivamente para `verde`, em `bin/tentativa.py:98-120`.

## 2. Verde indevido nas sequências adversariais [nao verificado]

| Sequência | Resultado da leitura |
|---|---|
| Supervisor morre antes de gravar | Nenhuma tentativa registrada. |
| Morre após `abriu`, antes do lançamento | Sem fechamento, portanto `sem fim` se a unidade estiver ausente. |
| Supervisor morre durante a porta | A espera acontece em sessão própria. C8 comprova o caso KILL do supervisor seguido de término verde. | [nao verificado]
| Supervisor morre depois do fechamento | A consulta continua baseada no arquivo. |
| TERM ou stop do principal vivo | C2/C3 exigem vermelho mesmo quando o resultado cru é `success`. |
| Dois lançamentos simultâneos | Identificadores distintos e quatro linhas no ensaio C13. Colisão aleatória não está excluída matematicamente. |
| Linha cortada, abertura duplicada ou fechamento órfão | A integridade impede verde. | [nao verificado]
| Fechamento duplicado | Impede verde, mas pode aparecer como `vermelho` mesmo sem fechamento único confiável. | [nao verificado]
| Edição deliberada | Um par sintaticamente válido pode produzir verde. | [nao verificado]
| Disco cheio e reboot | Pode perder o fechamento. Persistência após reinício [nao verificado]. |
| Relógio retrocede | Pode inverter as horas declaradas. O verde depende da ordem das linhas e do fechamento, sem comparação de horários. | [nao verificado]

Fontes dessas sequências em `bin/tentativa.py:31-74,98-152`, `bin/tests/test_tentativa.sh:116-126,165-212,228-243`. As exceções deliberadas de disco, reboot e edição estão em `x_2_desenho.md:214-224`.

Os casos B2 e B3 são os caminhos relevantes de verde indevido que permanecem abertos. [nao verificado]

## 3. Tentativa terminada sem resultado e descendentes

Sim. A abertura antecede a criação da pasta de evidência e o lançamento. Uma falha posterior deixa somente `abriu`. C6 demonstra essa situação com pasta inexistente. Uma falha de escrita do gancho também deixa a tentativa sem fechamento. `bin/tentativa.py:31-40,82-87,128-146`, `bin/tests/test_tentativa.sh:191-195`.

O teto configurado admite ainda uma fase de parada de 60 segundos. C9 comprova o resultado `timeout/exited/0`, mas não inspeciona diretamente a sobrevivência do descendente durante a parada. O dado informa `sobras=0` ao final. `bin/tentativa.py:141-143`, `bin/tests/test_tentativa.sh:208-212`, `x_4_provas.txt:1`.

## 4. Segredos

- **Registro.** Argumentos e valores das variáveis de ambiente não são serializados diretamente. `bin/tentativa.py:19-21,82-87,129-130`.
- **Diário.** A descrição contém obra, passo e tipo. C11 procura o segredo do argumento no diário e no registro, e o ensaio fornecido ficou verde. `bin/tentativa.py:140`, `bin/tests/test_tentativa.sh:213-227`, `x_4_provas.txt:1,16`.
- **Tela.** A chamada de `systemd-run` herda os descritores do supervisor. A saída da porta vai para a evidência. Diagnósticos de erro do systemd e exposição de valores do ambiente nessas condições estão [nao verificado]. `bin/tentativa.py:138-151`.

C11 verifica um argumento numa execução bem-sucedida. A mesma cobertura para um segredo passado pelo ambiente está [nao verificado]. `bin/tests/test_tentativa.sh:150-164,213-227`.

## 5. Dispensa

A dispensa exige simultaneamente falha em `systemctl --user show`, execução sem argumento de seleção e sucesso anterior dos quatro casos C10, C12, C14 e C15. Com barramento acessível, o alvo padrão executa os quinze. `bin/tests/test_tentativa.sh:244-254`.

A bateria pode dispensar os onze na própria VM com systemd funcionando no host, pois seu isolamento monta `/run` vazio e separa a rede. A disponibilidade medida é a do barramento dentro desse isolamento. `bin/suite_impacto_host.sh:241-243,456-462`.

A linha fica retida quando um selo posterior cai. Em uma bateria integralmente verde, o coletor aceita qualquer linha iniciada por `DISPENSADOS ` proveniente de `test_tentativa.sh`. Portanto, a autenticidade da frase depende do selo. O ramo normal que executa os quinze não emite a dispensa. `bin/suite_impacto_host.sh:56-90`, `bin/tests/test_tentativa.sh:245-254`.

**O alvo `vm` exige os quinze.** Tem argumento de seleção, não entra na dispensa e falha quando falta barramento. O controle fornecido confirma esse comportamento. `bin/tests/test_tentativa.sh:244-254`, `x_4_provas.txt:1-2,20`.

## 6. Consumidores da bateria

| Consumidor | Efeito da linha nova |
|---|---|
| Volta, `_roda_host` | Repassa a saída para stderr. Aceita rc 0 diretamente. Para rc 1, usa o prefixo do diagnóstico. `bin/volta_intermediaria.sh:16-28`. |
| Impacto | Encaminha stderr e decide pelo retorno do processo. `bin/suite_impacto.py:300-306`. |
| Suíte | Guarda diagnóstico no `.porque`; a seleção de testes vem por stdout separado. `bin/suite.sh:260-281`. |
| Volta completa | Copia `.porque` para o log e conta labels pelo padrão ` <- `. A linha nova não corresponde a esse padrão. `bin/volta_intermediaria.sh:85-87`. |
| Selo do censo | Filtra prefixos conhecidos e exige as linhas próprias da certificação. A dispensa fica fora desse filtro. `bin/tests/test_censo_antes_da_vaga.sh:238-260`. |
| Selos da integração | Conferem ordem, origem da dispensa e preservação do diagnóstico vermelho. `bin/tests/test_suite_impacto.py:761-789`. |

A saída vermelha continua antecedendo e impedindo a publicação dos resumos acumulados. A alteração preserva essa classificação. `bin/suite_impacto_host.sh:56-90`.

Os lançadores externos à cópia e seus eventuais analisadores de log estão [nao verificado].

## 7. Teto e segundo aval

O primeiro aval aceita o teto e o encerramento quando ultrapassado. O segundo aceita uma mudança específica na bateria. Mesmo interpretando essa integração como adicional autorizada, permanecem as 254 linhas do selo novo perante o limite de 250. B1 independe da contagem das linhas de integração. `x_3_avais.txt:1-2`, `x_2_desenho.md:231-235`, `bin/tests/test_tentativa.sh:254`.

## 8. Pronto

O anexo relata os quinze casos verdes na VM, os quinze no alvo padrão, os controles sem barramento, impacto, mundo, ruff, dezoito mutantes mortos e nenhuma sobra. `x_4_provas.txt:1-20`.

A prova dos quinze deverá acompanhar cada pouso que toque o registro, conforme o segundo aval. A semana de uso real da volta continua pendente. É a utilização efetiva do supervisor com a porta real que permitirá verificar a completude das tentativas nessa semana. O desenho condiciona o orquestrador a esse pronto. `x_3_avais.txt:1-2`, `x_2_desenho.md:235-244`. [nao verificado]

## 9. Leitores antecipados

Não identifiquei consumidor operacional do registro no diff fornecido. Existem os leitores internos de `lanca`, `estado` e o selo. A bateria lê uma frase do selo, não o JSONL. `bin/tentativa.py:104,147`, `bin/tests/test_tentativa.sh:44-80`, `bin/suite_impacto_host.sh:75-79`.

C15 pesquisa ocorrências literais de `registro.jsonl` nos arquivos Python e shell de `bin` e `app`. Essa pesquisa tem mordida demonstrada, embora sua cobertura seja limitada à forma literal procurada. `bin/tests/test_tentativa.sh:127-149`.

## 10. Mordida dos dezoito defeitos

| Grupo | Mordida relatada |
|---|---|
| T1–T3 | VM indevidamente verde, dispensa incompleta, falha de C10 aceita. | [nao verificado]
| I1–I3 | Origem incorreta da linha e ordem incorreta dos diagnósticos. |
| M1–M3 | Verde aceitando resultado, forma ou código incompatível. | [nao verificado]
| M4–M6 | Ausência confundida com sucesso, lançamento sem abertura, TERM verde. | [nao verificado]
| M7–M9 | Perda do significado do 75, perda do fechamento após KILL, segredo no diário. |
| N1–N3 | Fechamento órfão, campo duplicado e abertura duplicada. |

O dado apresenta as dezoito mortes com diagnóstico. `x_4_provas.txt:2-19`. Os diffs individuais dos mutantes e a reprodução independente de cada morte estão [nao verificado].

A lacuna mais grave é a interrupção depois de o principal sair zero, com descendente ainda vivo. C2/C3 e C9 exercitam partes distintas dessa sequência. Nenhum deles exige vermelho na combinação de B3. Também falta exercitar a associação do fechamento à invocação correta, objeto de B2. `bin/tests/test_tentativa.sh:165-178,208-212,116-126`.

## Fila

1. **F1 — Durabilidade, disco e edição do arquivo.** Destino ESMERIL, conforme os buracos expressos do desenho. `bin/tentativa.py:31-40`, `x_2_desenho.md:214-224`.
2. **F2 — Consulta de vida e leitura em instantes distintos.** Pode apresentar estado transitório durante nascimento ou término. Destino etapa dos leitores. `bin/tentativa.py:98-117`.
3. **F3 — Duração da parada e descendentes externos.** Destino isolamento da volta e da inteira. `bin/tentativa.py:141-143`, `x_2_desenho.md:219,243`.
4. **F4 — Segredos em ambiente e diagnósticos de falha.** Destino esmeril da exposição da porta. `bin/tests/test_tentativa.sh:213-227`.
5. **F5 — Executor anterior ao pouso.** Uma volta lançada pela versão antiga da porta utiliza seu próprio coletor, que ainda não repete a dispensa. Destino conferência do pouso. `bin/volta_intermediaria.sh:15-18`, `bin/suite_impacto_host.sh:75-89`.
6. **F6 — Limite do censo literal de leitores.** Destino etapa dos leitores autorizados. `bin/tests/test_tentativa.sh:127-149`.

A conclusão decorre do teto literal, das divergências identificadas e da regra de que dúvida bloqueia. `CLAUDE.md:165-172`, `x_3_avais.txt:1-2`.

## 23/12 18:37 · sessao d96e752dc366 · O196 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED na BASE, suite e mutantes na pista | onde: app/ponto/management/commands/recalcular_fechamento.py:78

## Entrega O196 — volta 1

- Comando **+73/-6**, total de 79 linhas de diff. Fotografa `DiaPago` das duas versões, por competência e empresa, em uma consulta por instante. `app/ponto/management/commands/recalcular_fechamento.py:78-89`.
- Imprime contadores por versão e tipo, rubricas alteradas com unidades, inclusive redistribuições com delta líquido zero, e IDs alterados fora de `--colabs`. `app/ponto/management/commands/recalcular_fechamento.py:128-162`.
- JSON ampliado com `colabs`, `dias_antes` e `dias_depois`. DRY apresenta as contagens atuais. Falha na leitura diária final preserva a foto mensal, informa o tipo da exceção e relança o erro. `app/ponto/management/commands/recalcular_fechamento.py:172-238`.
- **14 testes novos**, pela porta `call_command`, com relógio fixado e escrita controlada no banco de teste. O controle da guarda usa o serviço real. `app/ponto/tests/test_o208_contador_do_recalculo.py:50,112-340`.

## Verificações locais

| Verificação | Resultado |
|---|---|
| `py_compile` dos dois arquivos | OK |
| `git diff --check` | OK |
| `git apply --check` dos cinco mutantes | OK |
| `py_compile` dos cinco mutantes | OK |
| RED na BASE, suite e morte efetiva dos mutantes | [nao verificado] | [nao verificado]

Diff restrito aos dois arquivos autorizados, conferido por `git status --short`. A certificação permanece com Code e opus.

LEI-AKITA: origem=recalcular_fechamento.py::foto_dia, testemunha=FechamentoMensal e DiaPago gravados, RED=apply que move exclusivamente DiaPago, quem-mais-le=O208 e consumidores da saída/JSON, juizes novos=0, padrao=CQRS com projecoes reconstruiveis

`CLAUDE.md:11-30`, `app/docs/GLOSSARIO.md:25`.

## RED esperado por teste [nao verificado]

Resultados dinâmicos [nao verificado]. Todas as linhas abaixo referem-se a `app/ponto/tests/test_o208_contador_do_recalculo.py`.

| Linha | Caso | RED esperado na BASE | Mutação que deve matar |
|---|---|---|---|
| 137 | Dia muda, soma mensal igual | Ausência do contador de dois dias mudados | Ignorar redistribuição com delta líquido zero |
| 160 | Só oráculo muda | Ausência do contador do oráculo | M1 |
| 170 | Linha zerada apagada | Ausência de `apagadas=1` | M3 |
| 177 | Linha zerada incluída | Ausência de `incluidas=1` | Zerar inclusões |
| 188 | Recriação idêntica | Ausência do contador diário zerado | M2 |
| 204 | Só mês muda | Ausência da foto diária intacta | Suprimir foto diária quando só o mensal muda |
| 213 | Outra empresa | Ausência do contador restrito à empresa | M4 |
| 224 | Alteração fora de `--colabs` | Ausência da alteração e do alerta | Recortar a fotografia pela lista solicitada |
| 240 | Ajuste mensal | Ausência dos contadores separados | M5 |
| 252 | Furo, detalhe e limiar | Ausência do contador de três linhas mudadas | Omitir metadados ou alterar o limiar |
| 275 | DRY | Ausência das contagens atuais | Retirar apresentação diária do DRY |
| 291 | Guarda 09 | Ausência da foto diária intacta | Omitir fotografia na competência guardada |
| 305 | Erro antes | Exceção esperada não ocorre | Omitir leitura inicial ou engolir sua falha |
| 317 | Erro depois | Exceção esperada não ocorre | Engolir a falha final ou abandonar a foto mensal |

## Quem mais lê

- O208 importa `RUBRICAS` e `foto`. `app/ponto/tests/test_o208_contador_do_recalculo.py:36`.
- Guarda c11n lê `processados` do JSON. `app/ponto/tests/test_feriado_guarda_c11n.py:207-214`.
- Guarda 10 B verifica rótulos, caminho da foto, DRY e vigia. `app/ponto/tests/test_guarda_10_b.py:69-111`.
- `aplicar_janela_he_total` chama a porta por empresa. `app/ponto/management/commands/aplicar_janela_he_total.py:137-146`.
- Operador confere o escopo e identifica reversões individuais. `app/docs/PENDENTES_RONALD.json:3043-3050`.

## Mutantes

Patches independentes sobre a cópia curada. Aplicabilidade verificada com `git apply --check`. Morte efetiva [nao verificado].

**M1 — ler somente motor.** Caso que deve matar o mutante em `app/ponto/tests/test_o208_contador_do_recalculo.py:160`.

```diff
diff --git a/app/ponto/management/commands/recalcular_fechamento.py b/app/ponto/management/commands/recalcular_fechamento.py
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -78,7 +78,7 @@
 def foto_dia(mes, ano, empresa_id=None):
     """DiaPago gravado por versao e tipo, inclusive os ajustes sem data."""
     from ponto.models import DiaPago
-    qs = DiaPago.objects.filter(mes=mes, ano=ano, versao__in=VERSOES)
+    qs = DiaPago.objects.filter(mes=mes, ano=ano, versao='motor')
     if empresa_id:
         qs = qs.filter(colaborador__empresa_id=empresa_id)
     grupos = {v: {DiaPago.TIPO_DIA: [], DiaPago.TIPO_AJUSTE: []} for v in VERSOES}
```

**M2 — comparar por PK.** A recriação idêntica passa a indicar inclusão e exclusão. Caso em `app/ponto/tests/test_o208_contador_do_recalculo.py:188`.

```diff
diff --git a/app/ponto/management/commands/recalcular_fechamento.py b/app/ponto/management/commands/recalcular_fechamento.py
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -83,7 +83,7 @@
         qs = qs.filter(colaborador__empresa_id=empresa_id)
     grupos = {v: {DiaPago.TIPO_DIA: [], DiaPago.TIPO_AJUSTE: []} for v in VERSOES}
     for linha in qs.order_by('colaborador_id', 'data').values(
-            'colaborador_id', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
+            'colaborador_id', 'pk', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
         linha['data'] = linha['data'].isoformat() if linha['data'] is not None else None
         grupos[linha['versao']][linha['tipo']].append(linha)
     return grupos
@@ -136,7 +136,7 @@
                 continue
             totais = [0] * 5
             for tipo, linhas in grupos.items():
-                a, b = ({(l['colaborador_id'], l['data']): l for l in registros}
+                a, b = ({(l['colaborador_id'], l['pk']): l for l in registros}
                         for registros in (linhas, depois[versao][tipo]))
                 incluidas, apagadas = b.keys() - a.keys(), a.keys() - b.keys()
                 mudadas, rubricas_mexidas = set(), set()
```

**M3 — ignorar linha apagada.** A exclusão zerada deixa de ser contada. Caso em `app/ponto/tests/test_o208_contador_do_recalculo.py:170`.

```diff
diff --git a/app/ponto/management/commands/recalcular_fechamento.py b/app/ponto/management/commands/recalcular_fechamento.py
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -138,9 +138,9 @@
             for tipo, linhas in grupos.items():
                 a, b = ({(l['colaborador_id'], l['data']): l for l in registros}
                         for registros in (linhas, depois[versao][tipo]))
-                incluidas, apagadas = b.keys() - a.keys(), a.keys() - b.keys()
+                incluidas, apagadas = b.keys() - a.keys(), set()
                 mudadas, rubricas_mexidas = set(), set()
-                for chave in a.keys() | b.keys():
+                for chave in b.keys():
                     la, lb = a.get(chave, {}), b.get(chave, {})
                     rubricas = {r for r in RUBRICAS_DIA if abs(la.get(r, 0) - lb.get(r, 0)) >= LIMIAR}
                     rubricas_mexidas.update(rubricas)
```

**M4 — retirar recorte de empresa.** A linha da outra empresa entra na fotografia. Caso em `app/ponto/tests/test_o208_contador_do_recalculo.py:213`.

```diff
diff --git a/app/ponto/management/commands/recalcular_fechamento.py b/app/ponto/management/commands/recalcular_fechamento.py
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -79,8 +79,6 @@
     """DiaPago gravado por versao e tipo, inclusive os ajustes sem data."""
     from ponto.models import DiaPago
     qs = DiaPago.objects.filter(mes=mes, ano=ano, versao__in=VERSOES)
-    if empresa_id:
-        qs = qs.filter(colaborador__empresa_id=empresa_id)
     grupos = {v: {DiaPago.TIPO_DIA: [], DiaPago.TIPO_AJUSTE: []} for v in VERSOES}
     for linha in qs.order_by('colaborador_id', 'data').values(
             'colaborador_id', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
```

**M5 — misturar ajuste com dia.** Os contadores por tipo deixam de representar o gravado. Caso em `app/ponto/tests/test_o208_contador_do_recalculo.py:240`.

```diff
diff --git a/app/ponto/management/commands/recalcular_fechamento.py b/app/ponto/management/commands/recalcular_fechamento.py
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -85,7 +85,7 @@
     for linha in qs.order_by('colaborador_id', 'data').values(
             'colaborador_id', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
         linha['data'] = linha['data'].isoformat() if linha['data'] is not None else None
-        grupos[linha['versao']][linha['tipo']].append(linha)
+        grupos[linha['versao']][DiaPago.TIPO_DIA].append(linha)
     return grupos
 
 
```

**Pronto para a pista.** Construção e verificações estáticas concluídas. Certificação dinâmica [nao verificado].

## 23/12 18:32 · sessao 95f44be7a2c3 · IA-RESPONDE-INDISPONIVEL · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: seguir rito de pouso | onde: app/templates/core/_copiloto.html:171

1. **Envio.** Clique, Enter e tecla repetida passam por `enviar()`. A segunda pergunta espera. Fechar, reabrir ou alternar IA/Pautas conserva a trava. Outra aba do navegador ou nova página permite outro envio. Restaurar histórico apenas desenha bolhas. (`_copiloto.html:171`, `:153`, `:198`, `:272`, `:337`)

2. **Estado.** Escrevem `env.disabled` as linhas 173 e 190. Leem a trava na 171, o navegador pelo botão desabilitado e a sonda em `test_smoke_clique_ia_perguntar.py:106`. JSON inválido cai no `catch` e destrava. Exceção síncrona após desabilitar ou conexão que nunca conclui pode manter a trava. Ocorrência real [nao verificado]. (`_copiloto.html:173`, `:190`)

3. **Texto, foco e histórico.** A guarda antecede a bolha e a limpeza do campo. O foco retorna na conclusão. O X oculta, o ícone da navbar limpa o histórico, e uma resposta pendente pode repovoá-lo depois. Esses comportamentos já existiam. (`_copiloto.html:142`, `:171`, `:190`, `:201`, `:207`)

4. **Bloqueio do x_4 fechado para o caso de origem.** O corte antigo produziu `HTTPStatusError`. Com o core desistindo primeiro, a medição produziu `ReadTimeout`, contemplado pela frase nova. A configuração declara 75 s e três processos, perante 60 s do core. Corte abrupto com reset e exceção efetiva em produção [nao verificado]. (`x_7_corte_real_medido.txt:2`, `:6`, `docker-compose.mensageria.yml:24`, `app/core/views_ia.py:26`, `:935`)

5. **Teste morde.** Controle com 69 testes verdes, M1 detecta POST duplicado, M2 detecta texto apagado e M3 detecta ausência de destravamento. A sonda dispara ambos os Enter no mesmo turno e força a conclusão. Pode deixar escapar destravamento prematuro assíncrono e falhas de rede real. (`x_3_placar.txt:1`, `:3`, `:4`, `:5`, `app/core/tests/test_smoke_clique_ia_perguntar.py:111`, `:118`, `:144`)

6. **Duas cascas.** O painel entra pela `base.html:418`. O selo percorre transitivamente includes e extends, confirma presença na casca admin e ausência na casca colaborador. (`app/core/tests/test_selo_copiloto_so_na_casca_admin.py:18`, `:35`, `:38`)

7. **Alcance.** O diff acrescenta log de classe da exceção e duração. A frase nova entra no histórico existente. Nenhuma nova escrita de negócio, alteração de permissão, prompt ou modelo. O efeito visual alcança as páginas que incluem o painel admin. (`app/core/views_ia.py:885`, `:935`, `:942`, `_copiloto.html:146`, `app/templates/base.html:418`)

**Fila — destino ESMERIL**

- Ciclo de vida entre páginas, abas e histórico encerrado. (`_copiloto.html:141`, `:201`)
- Conexão pendente indefinidamente e cobertura do destravamento assíncrono. (`_copiloto.html:182`, `test_smoke_clique_ia_perguntar.py:111`)
- Status com JSON válido que não seja objeto. (`app/core/views_ia.py:60`)
- Erro transitório interno do modelo. (`mensageria/nucleo/copiloto.py:664`)

Execuções independentes e comportamento em produção [nao verificado].

## 23/12 18:29 · sessao 84d2675caf67 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: bin/suite_impacto_host.sh:75

## Diff

- `bin/suite_impacto_host.sh:19-90` — seis linhas acrescentadas. Guarda a linha `DISPENSADOS ` de `test_tentativa.sh` e publica-a antes do resumo final da bateria.
- `bin/tests/test_suite_impacto.py:761-789` — 30 linhas acrescentadas, com quatro casos.

## RED-CERTO

| Caso | Base | Cópia | Prova |
|---|---|---|---|
| Dispensa | VERMELHO, linha ausente | Verde | `test_suite_impacto.py:781` | [nao verificado]
| Outro selo | Verde | Verde | `test_suite_impacto.py:768` | [nao verificado]
| Com barramento simulado | Verde | Verde | `test_suite_impacto.py:769` | [nao verificado]
| Vermelho posterior | Verde | Verde | `test_suite_impacto.py:782-789` | [nao verificado]

Execução local de `bin/tests/test_suite_impacto.py` — **90 testes, OK**.

## Mutantes

Os três foram aplicados individualmente com `git apply`, exercitados e revertidos. [nao verificado]

**M1** — captura a dispensa de qualquer selo. Morto pelo controle `outro selo` em `bin/tests/test_suite_impacto.py:781`.

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -72,7 +72,8 @@
           'censo_antes_da_vaga: origem='*) resumo_censo="$linha" ;;
         esac
       done <<< "$saida"
-    elif [ "${selo##*/}" = test_tentativa.sh ]; then
+    fi
+    if true; then
       while IFS= read -r linha; do
         if [[ "$linha" == 'DISPENSADOS '* ]]; then resumo_tentativa="${selo##*/}: $linha"; fi
       done <<< "$saida"
```

**M2** — imprime imediatamente. Morto pelo vermelho posterior, cujo rc passou de 1 para 71 (`bin/tests/test_suite_impacto.py:787`).

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -74,7 +74,7 @@
       done <<< "$saida"
     elif [ "${selo##*/}" = test_tentativa.sh ]; then
       while IFS= read -r linha; do
-        if [[ "$linha" == 'DISPENSADOS '* ]]; then resumo_tentativa="${selo##*/}: $linha"; fi
+        if [[ "$linha" == 'DISPENSADOS '* ]]; then printf '%s\n' "${selo##*/}: $linha"; fi
       done <<< "$saida"
     fi
     n=$((n + 1))
```

**M3** — imprime depois de `SELOS HOST`. Morto pela comparação da saída em `bin/tests/test_suite_impacto.py:781`.

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -86,8 +86,8 @@
   # Devolve a prova junto do verde da bateria, preservando o diagnostico inicial [nao verificado]
   # de um selo posterior que cair (a porta de volta classifica por esse inicio).
   if [ -n "$resumo_censo" ]; then printf '%s\n' "$resumo_censo"; fi
+  printf 'SELOS HOST: %d verde(s)\n' "$n" [nao verificado]
   if [ -n "$resumo_tentativa" ]; then printf '%s\n' "$resumo_tentativa"; fi
-  printf 'SELOS HOST: %d verde(s)\n' "$n" [nao verificado]
 }
 
 # Dado do MUNDO: somente comandos fixos do executor, nunca codigo da candidata.
```

## Quem mais lê

- `bin/volta_intermediaria.sh:18-25` — encaminha a saída e classifica o vermelho pelo início.
- `bin/suite_impacto.py:303-306` — propaga a saída e o rc.
- `bin/tests/test_censo_antes_da_vaga.sh:249-256` — seleciona os prefixos do censo e do resumo final.
- `bin/tests/test_suite_impacto_host_mundo.sh:454-498` — verifica os resumos existentes.

LEI-AKITA: origem=bin/suite_impacto_host.sh:75, testemunha=bin/tests/test_tentativa.sh:248, RED=bin/tests/test_suite_impacto.py:761, quem-mais-le=bin/volta_intermediaria.sh:18, juizes novos=0, padrao=n/a (instrumento)

Perguntas de lei: 0 (`CLAUDE.md:31`).

Pendente de certificação pelo Code e opus. Bateria real, selo mundo, prova da VM e produção: [nao verificado].

## 23/12 18:26 · sessao f93ff9555ba0 · IA-RESPONDE-INDISPONIVEL · construtor · origem=Code

RESUMO: verde | proximo: executar RED-CERTO, controles e mutantes nas pistas | onde: app/templates/core/_copiloto.html:171

## Diff

- Uma linha de produto impede novo envio enquanto `env.disabled` estiver ativo, antes de limpar o campo ou desenhar a bolha. `app/templates/core/_copiloto.html:171`
- A liberação continua no encerramento da cadeia de resposta e erro. `app/templates/core/_copiloto.html:188-190`
- Smoke ampliado com dois Enter consecutivos enquanto o primeiro POST permanece pendente. `app/core/tests/test_smoke_clique_ia_perguntar.py:203-223`

## RED esperado

| Caso | Resultado esperado |
|---|---|
| BASE/M1 | Vermelho, dois POSTs durante a espera. Teste:213 | [nao verificado]
| M2 | Vermelho, segunda pergunta apagada. Teste:214 | [nao verificado]
| M3 | Vermelho, botão permanece travado após erro. Teste:221 | [nao verificado]
| Resposta ou erro na cópia | Verde, Enter envia a pergunta preservada. Teste:222 | [nao verificado]
| Clique e campo vazio | Verde, controles existentes. Teste:175,194 | [nao verificado]

Execução desses casos [nao verificado]. A prova da outra casca está indicada no smoke (:18) e reside no grafo de includes de `app/core/tests/test_selo_copiloto_so_na_casca_admin.py:35-44`.

## Mutantes

Os três patches passaram em `git apply --check` sobre a cópia. A morte pelos testes permanece [nao verificado]. [nao verificado]

**M1 — retirar a trava**

```diff
diff --git a/app/templates/core/_copiloto.html b/app/templates/core/_copiloto.html
--- a/app/templates/core/_copiloto.html
+++ b/app/templates/core/_copiloto.html
@@ -168,7 +168,6 @@
           if(!mudo){guardar(quem,texto,cor);}
         }
         function enviar(){
-          if(env.disabled)return;
           var q=(txt.value||'').trim(); if(!q)return;
           bolha('Voce',q,'#f1f3f4'); txt.value=''; env.disabled=true;
           var fd=new FormData(); fd.append('pergunta',q);
```

**M2 — travar depois de limpar**

```diff
diff --git a/app/templates/core/_copiloto.html b/app/templates/core/_copiloto.html
--- a/app/templates/core/_copiloto.html
+++ b/app/templates/core/_copiloto.html
@@ -168,9 +168,10 @@
           if(!mudo){guardar(quem,texto,cor);}
         }
         function enviar(){
+          var q=(txt.value||'').trim(); if(!q)return;
+          txt.value='';
           if(env.disabled)return;
-          var q=(txt.value||'').trim(); if(!q)return;
-          bolha('Voce',q,'#f1f3f4'); txt.value=''; env.disabled=true;
+          bolha('Voce',q,'#f1f3f4'); env.disabled=true;
           var fd=new FormData(); fd.append('pergunta',q);
           try{
             var hist=JSON.parse(localStorage.getItem(CHAVE)||'[]').slice(-6)
```

**M3 — liberar somente após sucesso**

```diff
diff --git a/app/templates/core/_copiloto.html b/app/templates/core/_copiloto.html
--- a/app/templates/core/_copiloto.html
+++ b/app/templates/core/_copiloto.html
@@ -185,9 +185,9 @@
               if(!r.ok){throw new Error('http '+r.status);}
               return r.json();
             })
-            .then(function(d){bolha('IA-HASNER',d.resposta||'Sem resposta agora.','#e8f0fe');})
+            .then(function(d){bolha('IA-HASNER',d.resposta||'Sem resposta agora.','#e8f0fe');env.disabled=false;})
             .catch(function(e){bolha('IA-HASNER','Nao consegui falar com o assistente agora ('+e.message+').','#fee2e2');})
-            .then(function(){env.disabled=false;txt.focus();});
+            .then(function(){txt.focus();});
         }
         function abrirPainel(){
           p.style.display='flex'; b.classList.add('hx-ia-aberto');
```

## Censo de leitores e escritores

- Clique e Enter chamam `enviar()` em `_copiloto.html:272-273`.
- Escritores de `env.disabled` em `_copiloto.html:173,190`.
- Leitores do template em `app/core/tests/test_ia_perguntar_rbac.py:187`, `test_contract_copiloto_dataset.py:83,163`, `test_selo_volta_ao_contexto.py:370,618`, `app/pautas/tests/test_selo_janela.py:42` e `test_selo_p2b_render.py:23`.

## Conferência

Sintaxe Python validada por AST e sintaxe JavaScript por V8, incluindo o stub e as sondas, sem execução. `git diff --check` passou nos dois arquivos autorizados. [nao verificado]

Django, Chromium, RED, mutantes em execução e suite [nao verificado]. Certificação a cargo do Code e do opus verificador. [nao verificado]

LEI-AKITA: origem=app/templates/core/_copiloto.html:170, testemunha=app/docs/LEIS-UI.md:56, RED=app/core/tests/test_smoke_clique_ia_perguntar.py:203, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth / fonte unica (app/docs/GLOSSARIO.md:11, realizado pela leitura de env.disabled em _copiloto.html:171)

## 23/12 18:26 · sessao 2567118bd337 · O196 · verificador · origem=Code

RESUMO: verde | proximo: liberar o pouso A conforme os recibos | onde: app/docs/CORTES.md:1568

### 1. Alcance do aval

Libera o B3 da ORDEM-CADASTRO-CELULA para **ambos os pousos, A e B**. O literal é “opcao (a), pousos A e B”. O PAREI consta como RESPONDIDA. (`x_1_aval.txt:1`, `x_2_pergunta.txt:1`)

A autorização não dispensa os demais selos, a suite verde ou o opus final exigido para B, nem estende a liberação do B3 à O196. (`CLAUDE.md:31-32,175-177`, `x_4_vivo.md:15-16`) [nao verificado]

### 2. Ordem entre K1 e O196

O trecho decisivo é “relanca a bateria de host do pouso A assim que a VM soltar, na frente do O196”. A precedência expressa recai sobre a bateria de A. (`x_1_aval.txt:1`) [nao verificado]

- **Construir O196 em cópia depois da bateria A e antes da bateria B:** não contraria, por si só, o literal do aval. (`app/docs/CORTES.md:1568`, fornecido em `x_4_vivo.md`)
- **Pousar O196 antes de B:** o literal do aval não determina expressamente essa relação. A ordem operacional registrada, porém, põe até o construtor da O196 atrás da bateria B. A L-105 também determina que a raia com suite verde pouse antes de abrir fatia nova na fila 1. (`x_4_vivo.md:4,13-16`, `app/docs/LEIS.md:133`)

Às 18:24, A tinha `rc=0`, 144 selos verdes, mas aguardava liberação do pouso. B ainda dependia de A. (`x_4_vivo.md:33-34`) [nao verificado]

### 3. Arquivos comuns e impedimentos vivos

O pedido da O196 delimita dois arquivos. (`x_3_brief_o196.md:8`)

- `app/ponto/management/commands/recalcular_fechamento.py`
- `app/ponto/tests/test_o208_contador_do_recalculo.py`

O recorte descreve A como cadastro da competência paga e B como pouso que inclui a V3. As listas completas dos arquivos modificados nesses dois pousos estão [nao verificado]. Portanto, a ausência de arquivos comuns está [nao verificado]. [nao verificado]

A regra aplicável à construção paralela diz “Obra que nao cruza ARQUIVO com a que esta na raia anda em AGENTE PROPRIO ao lado”. (`.claude/skills/raias-e-pouso/SKILL.md:36-38`)

Há duas restrições relevantes de ordem e disponibilidade:

- **L-105:** “RAIA COM SUITE VERDE POUSA ANTES DE SE ABRIR FATIA NOVA NA FILA 1”. A ainda aguarda pouso. O enquadramento do relançamento da O196, já aberta às 16:24, como abertura de fatia nova está [nao verificado]. (`app/docs/LEIS.md:133`, `x_4_vivo.md:7,34`)
- **Exclusividade da VM:** o CODEX-COM-BATERIA-V2 foi encerrado às 11:36 e restabeleceu a REGRA DO TETO DE HOST. A bateria B requer VM sem Codex. Isso impede concorrência com a bateria. A disponibilidade efetiva da VM no intervalo anterior a B está [nao verificado]. (`app/docs/CORTES.md:1411,1414,1418`, `x_4_vivo.md:34`)

Quanto ao conteúdo da O196, a foto existente lê `FechamentoMensal`, enquanto o serviço também lavra `DiaPago`. O escopo declarado é compatível com a LEI-AKITA 1, 2, 8 e 10. (`app/ponto/management/commands/recalcular_fechamento.py:57-72`, `app/ponto/services/fechamento.py:1468-1478,1535-1555`, `CLAUDE.md:11-15,29-34`)

### 4. ENTRADA-DE-OBRA

**Teto escrito.** “APETITE: 2 voltas; esta e a 1a, e a 2a so existe para acerto do verificador.” Satisfaz o item (5), “sem teto escrito, nao abre”. (`x_3_brief_o196.md:3`, `CLAUDE.md:277-278`)

### Fila

- Divergência de minuto do rearme, 15:41 no literal e 15:40 no BACKLOG. (`x_1_aval.txt:1`, `app/docs/BACKLOG.md:2234`, fornecido em x_4)
- A reserva da O196 atrás de B é uma decisão operacional registrada, mais restritiva que a precedência expressamente escrita no aval. (`x_4_vivo.md:4`, `x_1_aval.txt:1`)

**Veredito verde.** A sequência registrada permite cumprir integralmente a resposta de Ronald e respeitar as restrições de pouso e bateria. (`x_4_vivo.md:4,13-16,33-34`) [nao verificado]

## 23/12 18:26 · sessao fd527e0269eb · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: seguir pelo PEDIDO 2 | onde: bin/suite_impacto_host.sh:67-84

### 1. Cortes e leis vivas

- **Moratória:** cabe na exceção concedida ao registro. `app/docs/CORTES.md:821`: “excecao a moratoria de ferramenta so para esta fatia”.
- **Duas voltas gastas:** Ronald respondeu sabendo que “as 2 voltas acabaram” (`x_2_pergunta.txt:1`). A opção (a) autoriza a intervenção adicional específica na bateria (`x_1_aval.txt:1`).
- **Dispensa de testes:** `CLAUDE.md:194-196` exige aval para “qualquer atalho (fallback, pular teste, SKIP_TESTS)”. O aval autoriza os 11 casos mediante dispensa escrita e prova na VM (`app/docs/LEIS.md:658`, recorte x_4).
- O corte anterior que proíbe alterações em `suite_impacto_host.sh` e `test_suite_impacto.py` se refere à bateria host_cb1c da obra SELOS-LENTOS-CENSO-300 (`app/docs/CORTES.md:1061-1068`).

### 2. Escopo literal

Os dois pedidos cabem na resposta. A regra decisiva é “ESCOPO DO AVAL E' LITERAL” (`CLAUDE.md:29-30`).

O selo fornecido em x_7 executa C10, C12, C14 e C15 antes da dispensa, nomeia os 11 dispensados e tem o alvo `vm` que exige barramento (`x_7_test_tentativa.sh:244-254`). O PEDIDO 2 completa a obrigação de publicidade da dispensa (`x_3_brief.md:48-56`).

A obrigação recorrente da prova na VM está escrita, com a lacuna operacional descrita no item 4 (`x_3_brief.md:14`).

### 3. JUIZ-FECHADA

**Nenhum dos 12 itens é nomeado** no conteúdo integral do selo fornecido (`x_7_test_tentativa.sh:1-254`).

O critério literal é:

> `return p.startswith("bin/tests/") and any(_NOME_RE.search(t) for t in ler(p))`

`bin/codex_pergunta.sh:345-350`. A comparação considera a base e a candidata (`bin/codex_pergunta.sh:406-409`). O diff fornecido altera somente a seleção dos casos (`x_5_reg3.patch`).

**Codex constrói. Opus dá a leitura final com APROVA-DIFF.** O recibo é exigido também para arquivos comuns de `bin/`, conforme `.claude/skills/codex-e-agentes/SKILL.md:24-31` e `bin/disjuntor.py:2576`.

### 4. Garantia dos 11 casos na VM

**Conduta escrita.** O brief diz “E o que o pouso chama” (`x_3_brief.md:14`). [nao verificado]

A porta examinada chama `_roda_host "$WT"` (`bin/volta_intermediaria.sh:76`). A bateria inicializa `args=()` e executa os selos, reservando o argumento especial ao censo (`bin/suite_impacto_host.sh:48-55`).

**Fila:** o brief deixa em aberto quem chama `vm` em cada pouso futuro que tocar o registro, onde guarda a prova e quem confere seu rc. Uma porta que imponha essa obrigação na BASE [nao verificado]. [nao verificado]

### 5. Teto

Está escrito:

- “APETITE: 1 volta. So o arquivo de teste.” (`x_3_brief.md:4`). [nao verificado]
- “esta e a 2a e ultima metade da volta unica do aval; nao ha outra. Ate 6 linhas em bin/suite_impacto_host.sh.” (`x_3_brief.md:40`).

Atende à exigência de teto escrito de `CLAUDE.md:277-280`. O texto integral do aval anterior ESMERIL-REGISTRO-NOVO-2312-1458 [nao verificado].

### 6. Reconferência

**O PEDIDO 2 fecha a divergência anterior no contrato.**

O anexo x_8 confirma que a BASE captura a saída dos selos verdes, preserva apenas `resumo_censo` e imprime o resumo final (`x_8_suite_impacto_host_base.sh:54-84`).

D-1 a D-5 corrigem precisamente essa perda. O RED, os controles e os mutantes cobrem a identificação do selo, a posição da linha e a preservação do diagnóstico vermelho (`x_3_brief.md:48-56`).

Acrescentar `bin/suite_impacto_host.sh` e seu teste cabe no literal “a bateria roda os 4 casos e escreve que dispensou os 11” (`x_1_aval.txt:1`). Trata-se do encaixe técnico previsto em `.claude/skills/paradas-e-avais/SKILL.md:41-46`.

**Fila:** “construindo: so bin/tests/test_tentativa.sh” aparece na coluna **estado** do corte, enquanto a coluna **frase (literal)** contém o aval integral (`app/docs/CORTES.md:450` e `:1565`, recorte x_4). O estado registrado ficou desatualizado diante do PEDIDO 2.

**Fila:** a porta usa `$RAIZ/bin/suite_impacto_host.sh` (`bin/volta_intermediaria.sh:18`). Qual versão dessa porta será executada na prova do primeiro pouso [nao verificado].

A implementação do PEDIDO 2, seu RED/GREEN, os mutantes e a prova efetiva dos 15 casos na VM [nao verificado].

## 23/12 18:23 · sessao f5237722f5a5 · IA-RESPONDE-INDISPONIVEL · verificador · origem=Code

RESUMO: verde | proximo: colher construtor_enter e cumprir os portoes do pouso | onde: app/templates/core/_copiloto.html:170

**1. Cortes e leis vivas — sem bloqueio.**

- `app/docs/CORTES.md:1384-1387` — “Proibido: abrir outra volta na tela depois desta”. A restrição pertence à obra TELA-DO-COLAB-NAVEGADOR-V2. Outra moratória geral de tela [nao verificado].
- `app/docs/LEIS.md:116` — “a fila 2 de UI foi descongelada em raia propria, com nucleo intocado”.
- `app/docs/LEIS-UI.md:56-59` — “Toda acao que passa de um segundo trava o proprio botao e diz o que esta fazendo”. A trava do Enter atende à parte que impede a repetição.

**2. Escopo do aval — confere.**

- `app/docs/CORTES.md:1564` (x_4) — “a trava do Enter vai no pouso seguinte, junto da frase de demora”.
- `CLAUDE.md:31` — “ESCOPO DO AVAL E' LITERAL.”
- O brief limita a construção à trava e aos seus testes, sobre a base que contém a frase. Cabe no aval (x_3, D-1 a D-4). [nao verificado]
- Prazo e processos conferidos no código: `docker-compose.mensageria.yml:24` contém `--workers 3 --max-requests 0 --timeout 75`. A entrada em produção consta de `app/docs/BACKLOG.md:2770` (x_4).

**3. Conferência dos sítios — confere.**

| Sítio | Trecho literal |
|---|---|
| `app/templates/core/_copiloto.html:170-172` | `function enviar(){` … `txt.value=''; env.disabled=true;` |
| `app/templates/core/_copiloto.html:189` | `.then(function(){env.disabled=false;txt.focus();});` |
| `app/templates/core/_copiloto.html:271` | `env.addEventListener('click',enviar);` |
| `app/templates/core/_copiloto.html:272` | `if(e.key==='Enter'){e.preventDefault();enviar();}` |

O diff entre os dois hashes confirma que o template, o smoke e os demais leitores citados no brief são idênticos. Em `app/core/views_ia.py`, a BASE contém a frase `DEMOROU` (:31) e a resposta com motivo `demorou` (:939). O HEAD contém apenas o tratamento `servico_fora` (:928-930). A BASE também contém `app/core/tests/test_ia_demora_nao_e_indisponivel.py:40-65`.

Portanto, o pouso conjunto depende de preservar a BASE da frase, conforme x_3, D-4 e `app/docs/CORTES.md:1564` (x_4).

**4. Entrada de obra e rito — mão dupla.**

- Teto desta construção escrito no x_3 — “1 volta, mais 1 de acerto”. `CLAUDE.md:277-281` exige teto escrito e determina reduzir ou encerrar quando estourado. Consumo acumulado das voltas da obra [nao verificado].
- `bin/mao_unica.py:234-250,292` classifica pelos caminhos e autoridades atingidos. Os dois arquivos declarados no brief enquadram-se em mão dupla.
- `.claude/skills/cura-e-selos/SKILL.md:54-57` — “a verificacao FINAL pelo Codex verificador [...] no lugar do opus final; o Code confere o laudo [...] e pousa”. RED-CERTO e inteira verde continuam devidos (`CLAUDE.md:175-178`).

**5. Smoke — obrigatório, do Ronald.**

- `.claude/skills/front-ui/SKILL.md:15` — “template base (base.html/base_app.html e o que eles incluem) so com smoke de clique do Ronald nas DUAS cascas”.
- O include está em `app/templates/base.html:418`. O selo de ambas as cascas existe em `app/core/tests/test_selo_copiloto_so_na_casca_admin.py:35-45`, conforme a alternativa de prova pelo grafo da skill (:16).
- O smoke automatizado e o clique do Ronald permanecem portões distintos. Execução e resultado [nao verificado].

**Fila**

- O feedback explícito durante a espera previsto pela L5 continua pendente. O botão exibe “Enviar” e apenas muda `disabled` (`app/templates/core/_copiloto.html:124-125,172,189`).
- O comentário sobre o terceiro processo livre (`docker-compose.mensageria.yml:23`) diverge do pico de três perguntas informado em x_2. A correção do comentário consta do PROXIMO fornecido em x_4, fora dos arquivos do brief.

Nenhuma divergência impeditiva identificada nos trechos conferidos.

## 23/12 18:22 · sessao 0eec6e335557 · IA-LEITURAS-LENTAS · verificador · origem=Code

RESUMO: verde | proximo: dossie depois do pouso B da K1 | onde: app/docs/BACKLOG.md:1418

**1. Conferência do aval — VERDE** [nao verificado]

Nenhum conflito identificado com as leis lidas. O aval resolve expressamente a restrição anterior de escopo e mantém os limites de construção.

- `app/docs/PROMPTS.md:4327` (x_4) — “abre a obra com teto de 2 voltas, mesma resposta, atras da K1.”
- `app/docs/LEIS.md:660` (x_4) — “sem lei nova”.
- `.claude/skills/fila-e-dossie/SKILL.md:34-35` — “construtor [...] so abre com `logs/<OBRA>/DOSSIE/`”. O brief respeita essa precedência (`x_3_brief.md:1`).

**2. ENTRADA-DE-OBRA**

| Pergunta | Resposta |
|---|---|
| (1) Já faz ou é produção? | Defeito de desempenho de uma leitura do sistema. `app/docs/BACKLOG.md:1418` (x_4). |
| (2) Quanto afeta? | 6.881 chamados vivos na sombra, leitura de 23,6 s, sendo 15,6 s em 5.967 consultas. `x_2_pergunta.txt:1`. Colaboradores, dias e minutos por competência exigidos por `CLAUDE.md:263-269` — [nao verificado]. |
| (3) Cabe em saída existente? | Lista ao DP, cadastro e aviso não eliminam o custo da leitura executada pelo sistema. `CLAUDE.md:270-272`, `app/chamados/services/juizes_do_dia.py:92-98`. |
| (4) Depende de juiz em obra? | A precedência da K1 está expressa. A dependência de autoridade ainda em unificação deve ser conferida pelo dossiê. `CLAUDE.md:273-276`, `app/docs/BACKLOG.md:1418` (x_4). |
| (5) Apetite? | **Teto escrito de duas voltas**, conforme exigido por `CLAUDE.md:277-282`. Confirmado em `x_1_aval.txt:1` e `app/docs/CORTES.md:1567` (x_4). |

**3. Escopo literal e ordem**

`CLAUDE.md:31` — “Aval condicional que nao fecha na condicao = **PAROU** com o numero.”

“Mesma resposta” proíbe alterar predicados, universos, classificação e números entregues ao assistente. A autoridade permanece a existente, conforme `CLAUDE.md:14-16` — “leem a mesma autoridade”.

“Atras da K1” impõe concluir primeiro seus pousos, conforme `app/docs/BACKLOG.md:1418` (x_4) — “atras dos pousos da K1”. A conclusão efetiva do pouso B está [nao verificado].

**4. Leitura e contador no código**

- **Fila-idade:** `mensageria/nucleo/ferramentas.py:1156` — `idade = core_client.fila_idade(cliente)`. A frase “toda pergunta” tem uma exceção: `mensageria/nucleo/ferramentas.py:384-386` condiciona essa leitura a `if not _estrategia`.
- **Contador:** `app/chamados/services/fila.py:134` — `'sem_dia_do_fato': _sem_dia()`. A função está em `app/chamados/services/juizes_do_dia.py:75`.
- **Origem das consultas:** `app/chamados/services/juizes_do_dia.py:93-94` carrega os chamados com `celula_id` e chama `dias_do_fato(vivos)`. O laço em `app/chamados/juizes.py:190-191` alcança `return chamado.celula.data` na linha 103, sem a célula previamente carregada.
- **Leitores:** o contador integra o JSON da API (`app/api/views_mensageria.py:686`). O assistente não utiliza esse campo (`mensageria/nucleo/ferramentas.py:1161-1192`). Há consumidores diretos nos testes (`app/chamados/tests/test_e0_juizes_contador.py:124-148`). Consumidores externos da API estão [nao verificado].

**5. Sobreposição com obras vivas**

O recorte x_4 registra a dependência da ORDEM-CADASTRO-CELULA, mas não contém o conjunto de arquivos das obras em voo. Sobreposição efetiva de arquivos — [nao verificado].

Vale `app/docs/CORTES.md:920` — “Se sim, nao abre: vira fatia k/N da dona.”

**Fila de conferência:** a exceção à leitura de fila-idade, a medida de impacto da pergunta (2) e o censo de sobreposição permanecem pendentes nos limites acima. Nenhuma divergência impeditiva demonstrada pelos anexos e pelo código lido.

## 23/12 18:22 · sessao ff36f561dda2 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code executar controles na VM e matar mutantes | onde: bin/tests/test_tentativa.sh:247

### Diff

- `bin/tests/test_tentativa.sh:13,244` admite `vm` para executar os 15 casos.
- `bin/tests/test_tentativa.sh:245-250` dispensa explicitamente os 11 casos somente na chamada sem argumento e sem barramento.
- `bin/tests/test_tentativa.sh:251-254` preserva a exigência de barramento nas demais chamadas.
- Diff restrito ao arquivo autorizado. Corpos dos casos, prazo de 53 segundos e limpeza preservados (`bin/tests/test_tentativa.sh:5,18-30,102-243`).

### RED e controles

Executados com `XDG_RUNTIME_DIR` apontando para uma pasta vazia e `DBUS_SESSION_BUS_ADDRESS` removido do ambiente.

| Ensaio | Resultado observado |
|---|---|
| BASE, sem argumento | Quatro verdes, VERMELHO BARRAMENTO, rc 1 (`:246-248` da base) |
| Cópia, sem argumento | Quatro verdes, linha DISPENSADOS, rc 0 (`:246-250`) |
| Cópia, `vm` | VERMELHO BARRAMENTO, rc 1 (`:252`) |
| Cópia, `C1` | VERMELHO BARRAMENTO, rc 1 (`:252`) |
| Cópia, `todos` explícito | VERMELHO BARRAMENTO, rc 1 (`:252`) |
| Com barramento, sem argumento ou `vm` | Esperados 15 verdes (`:244-254`) [nao verificado] |

`bash -n` e `git diff --check` passaram.

### Mutantes

Os três patches passaram em `git apply --check` contra a cura. Execução dos mutantes pendente de certificação pelo Code.

**M1 — dispensa indevida no alvo `vm`.** O controle `vm` sem barramento deve matar o mutante pelo rc.

```diff
--- a/bin/tests/test_tentativa.sh
+++ b/bin/tests/test_tentativa.sh
@@ -244,7 +244,7 @@
 roda() { if [[ $alvo == todos || $alvo == vm || $alvo == "$1" ]]; then "$1"; echo "VERDE $1"; fi; } [nao verificado]
 if systemctl --user show -p Version --value > "$base/bus" 2>&1; then barramento=1; fi
 for c in C10 C12 C14 C15; do roda "$c"; done
-if (( ! barramento && $# == 1 )); then
+if (( ! barramento )) && { (( $# == 1 )) || [[ $alvo == vm ]]; }; then
     echo 'DISPENSADOS C1 C2 C3 C4 C5 C6 C7 C8 C9 C11 C13 por falta do systemd do usuario (rodam na prova da VM)'
     exit 0
 fi
```

**M2 — dispensa calada.** A exigência da linha completa com os 11 nomes deve matar o mutante.

```diff
--- a/bin/tests/test_tentativa.sh
+++ b/bin/tests/test_tentativa.sh
@@ -244,9 +244,8 @@
 roda() { if [[ $alvo == todos || $alvo == vm || $alvo == "$1" ]]; then "$1"; echo "VERDE $1"; fi; } [nao verificado]
 if systemctl --user show -p Version --value > "$base/bus" 2>&1; then barramento=1; fi
 for c in C10 C12 C14 C15; do roda "$c"; done
 if (( ! barramento && $# == 1 )); then
-    echo 'DISPENSADOS C1 C2 C3 C4 C5 C6 C7 C8 C9 C11 C13 por falta do systemd do usuario (rodam na prova da VM)'
     exit 0
 fi
 caso=BARRAMENTO
 (( barramento )) || falha "sem barramento de usuario: $(cat "$base/bus")"
```

**M3 — C10 falho produz verde.** Na prova, trocar temporariamente o rc esperado de C10 de 90 para 91 (`:105`). A cura deve falhar e o mutante deve produzir verde indevido. Restaurar a sonda após a prova. [nao verificado]

```diff
--- a/bin/tests/test_tentativa.sh
+++ b/bin/tests/test_tentativa.sh
@@ -241,7 +241,10 @@
 assert len(por_id) == 2 and all(v == ['abriu', 'fechou'] for v in por_id.values()), por_id
 PY
 }
-roda() { if [[ $alvo == todos || $alvo == vm || $alvo == "$1" ]]; then "$1"; echo "VERDE $1"; fi; } [nao verificado]
+roda() { if [[ $alvo == todos || $alvo == vm || $alvo == "$1" ]]; then
+    if [[ $1 == C10 ]]; then ( "$1" ) || :; else "$1"; fi
+    echo "VERDE $1" [nao verificado]
+fi; }
 if systemctl --user show -p Version --value > "$base/bus" 2>&1; then barramento=1; fi
 for c in C10 C12 C14 C15; do roda "$c"; done
 if (( ! barramento && $# == 1 )); then
```

### Leitores e pendências

- `bin/suite_impacto_host.sh:20,48-55` chama o selo sem argumento.
- `bin/tests/test_tentativa.sh:4-5` repassa os argumentos pela chamada `--limitado`.
- **Achado:** o selo emite a linha DISPENSADOS, mas a bateria captura a saída dos selos verdes e imprime seu resumo agregado (`bin/suite_impacto_host.sh:54-84`). A exibição da dispensa no log agregado permanece pendente.
- Execução com barramento real, chamada pelo pouso e certificação dos mutantes [nao verificado]. [nao verificado]
- Aval identificado no anexo `x_1_x_1_aval.txt`. Registro pelo identificador informado em `app/docs/LEIS.md` [nao verificado].

LEI-AKITA: origem=bin/tests/test_tentativa.sh:245-254, testemunha=systemctl --user:245, RED=sem argumento sem barramento:247, quem-mais-le=bin/suite_impacto_host.sh:55 e bin/tests/test_tentativa.sh:5, juizes novos=0, padrao=n/a (instrumento)

## 23/12 18:21 · sessao d246d4044589 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: conferir a preservacao da dispensa escrita na BASE | onde: bin/suite_impacto_host.sh:54-84

### 1. Cortes e leis vivas

- **Moratória:** a construção está autorizada pela exceção do registro. `app/docs/CORTES.md:821`: “excecao a moratoria de ferramenta so para esta fatia”. O aval novo restringe a intervenção ao teste (`app/docs/CORTES.md:1565`, recorte x_4).
- **Duas voltas gastas:** Ronald respondeu à pergunta que explicitava “as 2 voltas acabaram”. A opção (a) autoriza a intervenção adicional de escopo reduzido (`x_2_pergunta.txt:1`, `x_1_aval.txt:1`).
- **Dispensa de testes:** `CLAUDE.md:194-196` exige aval para “qualquer atalho (fallback, pular teste, SKIP_TESTS)”. O aval recebido autoriza precisamente os 11 casos, condicionado à dispensa escrita e à prova na VM (`app/docs/LEIS.md:658`, recorte x_4).

### 2. Escopo literal do brief

D-1 a D-6 cabem no aval. O alvo `vm`, os controles e os mutantes servem às condições autorizadas (`x_3_brief.md:11-20`).

**Bloqueio:** a bateria da cópia captura a saída dos selos em `saida="$(...)”`. Quando o rc é zero, conserva apenas o resumo específico de `test_censo_antes_da_vaga.sh` e imprime `SELOS HOST: %d verde(s)` (`bin/suite_impacto_host.sh:54-84`).

Assim, a linha de dispensa exigida por D-1 desapareceria do log da bateria pelo caminho normal de execução. Isso impede cumprir a condição literal “a bateria roda os 4 casos e escreve que dispensou os 11” (`x_1_aval.txt:1`). O comportamento desse consumidor na BASE a847cfa5 [nao verificado].

### 3. JUIZ-FECHADA e autores

O juiz considera o conteúdo do selo na base e na candidata. Trecho decisivo:

> `return p.startswith("bin/tests/") and any(_NOME_RE.search(t) for t in ler(p))`

`bin/codex_pergunta.sh:345-356,406-409`.

O conteúdo de `bin/tests/test_tentativa.sh` está ausente da cópia disponível. Se nomeia algum dos 12 itens [nao verificado].

O brief atribui a construção ao Codex. O rito registrado da obra prevê Opus final com APROVA-DIFF (`x_3_brief.md:1-8`, `x_4_vivo.md:9-11`). A classificação definitiva do selo depende da leitura de seu conteúdo (`CLAUDE.md:348-358`).

### 4. Garantia dos 11 casos na VM

É **conduta escrita** no material disponível. D-3 declara “E o que o pouso chama” (`x_3_brief.md:13`). [nao verificado]

A porta de pouso examinada chama `_roda_host "$WT"` e a suite inteira (`bin/volta_intermediaria.sh:75-82`). A bateria chama os selos sem argumento por padrão (`bin/suite_impacto_host.sh:48-55`). Essas portas não exigem o alvo `vm`.

**Fila:** o brief deixa em aberto quem chama `vm` em cada futuro pouso que tocar o registro, onde fica a prova e quem confere seu resultado. A existência dessa garantia mecânica na BASE [nao verificado]. [nao verificado]

### 5. Teto

Escrito expressamente: “APETITE: 1 volta. So o arquivo de teste.” (`x_3_brief.md:3`), atendendo ao requisito de `CLAUDE.md:277-280`. [nao verificado]

**Veredito:** vermelho exclusivamente pela perda da dispensa escrita no caminho da bateria examinada (`bin/suite_impacto_host.sh:54-84`).

## 23/12 18:18 · sessao 875514f6708d · O121 · construtor · origem=Code

RESUMO: verde | proximo: Code rodar o selo e o mutante na volta | onde: app/ponto/turnos.py:3457

- **Diff:** quatro ocorrências de `faltam` renomeadas para `ids_faltantes` (`app/ponto/turnos.py:3457-3460`). O conjunto das linhas 3443-3444 e o selo foram preservados.
- **RED esperado:** `test_MORDE_carregador_PLURAL_nao_recebe_um_pk`. Vermelho informado no anexo `x_2_vermelhos.txt:1`. O novo nome atende ao sufixo exigido pelo selo (`app/escala/tests/test_carregadores_contrato.py:56,83`).
- **Mutante:** restaurar `faltam` nas quatro ocorrências. Vermelho esperado pelo mesmo selo.
- **Leitores:** referências locais em `app/ponto/turnos.py:3458-3460` e inspeção por AST em `app/escala/tests/test_carregadores_contrato.py:83`.
- **Validação:** sintaxe Python e `git diff --check` passaram. Selo, mutante e suíte inteira [nao verificado]. Certificação a cargo do Code e do opus verificador. [nao verificado]
- **Padrão:** Identity Map, memo por identidade (`app/docs/GLOSSARIO.md:31`), empregado na carga de folgas (`app/ponto/turnos.py:3456-3461`).

LEI-AKITA: origem=app/ponto/turnos.py:3457, testemunha=app/escala/alimentacao.py:83, RED=app/escala/tests/test_carregadores_contrato.py:83, quem-mais-le=referências locais e selo AST, juizes novos=0, padrao=Identity Map (app/docs/GLOSSARIO.md:31).

Escopo literal do aval cumprido (CLAUDE.md:31).

## 23/12 16:29 · sessao b57388bb7d4b · O196 · leitura · origem=Code

RESUMO: achado | proximo: construtor volta 1 — foto das duas tabelas dentro da porta | onde: app/ponto/management/commands/recalcular_fechamento.py:57

# DOSSIE — O196 — FOTO DA RELAVRATURA

**Entrada:** x_1, linha O196 do BACKLOG, e x_2, ENTRADA-DE-OBRA, fornecidos nos anexos. Teto de duas voltas. Obra de mão única pelo caminho que toca. `app/docs/BACKLOG.md:1663`, `CLAUDE.md:163-165`

**Decisão:** a obra vale duas voltas curtas. Uma relavratura escreve duas tabelas e apresenta como testemunha somente uma delas. Existe também um consumidor do snapshot avulso que precisa ser considerado na migração. `app/ponto/management/commands/recalcular_fechamento.py:57-71`, `app/ponto/services/fechamento.py:1460-1472,1536-1554`, `bin/restore_relavratura_10_2026.py:32`

## 1. Mapa da porta

| Entrada | Caminho |
|---|---|
| Comando manual | `tenant_command recalcular_fechamento --schema=juliani --mes M --ano A [--apply]`. `app/ponto/management/commands/recalcular_fechamento.py:3,77-98` |
| Comando encadeado | `aplicar_janela_he_total` chama a porta com apply por empresa. `app/ponto/management/commands/aplicar_janela_he_total.py:137-146` |
| Tela | Botão de fechamento chama diretamente `recalcular_fechamento_mes`, por POST, e apresenta os colaboradores processados. `app/templates/ponto/fechamento.html:102-111,204-211`, `app/ponto/views.py:1254-1281` |
| Cron | Sem cron próprio do comando. A relavratura mensal também ocorre por evento, inclusive após a geração de células das 05:50. `app/config/crons.py:1239-1248` |
| Script | O snapshot O263 imprime o comando com o escopo congelado para execução pelo operador. `bin/snapshot_o263_comp10.py:173-189` |
| Runbook | A regravação de 22/12 prescreve snapshot prévio, comando com `--colabs --apply` e conferência posterior. `app/docs/CORTES.md:1250` |
| Instrução de outra porta | `aplicar_col900` instrui o operador a executar a relavratura. `app/ponto/management/commands/aplicar_col900.py:252` |

### Prova de uso

| Ocorrência documentada | Evidência |
|---|---|
| 05/10 | Competência 10, 568 processados e 572 fechamentos fotografados. `app/docs/BACKLOG.md:1663` |
| 17/10 | Quatro aplicações registradas com fotos. `app/docs/RELATO-ARQUIVO.md:633-635` |
| 05/12 | Quatro aplicações da competência 11, todas rc=0. `app/docs/RELATO.md:11619-11620` |
| 22/12 | Seis colaboradores processados, seis fechamentos mexidos de 625. `app/docs/RELATO.md:1675` |

Há prova documental de pelo menos cinco aplicações em dezembro nesses dois registros. Frequência total, distribuição por competência e conteúdo atual de `logs/` [nao verificado]. `app/docs/RELATO.md:11619-11620,1675`

O censo histórico da tela registrava zero uso em 18/09. Essa medida era da porta HTTP. `app/docs/CENSO_PORTAS.md:1-5,100`

**Decisão apoiada na saída:** conferir a aplicação contra o escopo e o DIFF autorizado, decidir manter ou reverter e identificar colaboradores para reversão individual. `app/docs/PENDENTES_RONALD.json:2726,3043-3050`

## 2. Censo de escritores e leitores

### 2.1. Dentro da relavratura

| Estado | Escritor | Leitor da fotografia |
|---|---|---|
| `FechamentoMensal` | `recalcular_fechamento_mes`: obtém ou cria a linha e persiste campos calculados. `app/ponto/services/fechamento.py:1198-1218,1395-1458` | `foto()`, com `CAMPOS` canônico. `app/ponto/management/commands/recalcular_fechamento.py:34,54-71` |
| `DiaPago`, motor | A mesma relavratura chama `dia_pago.lavrar`. A lavra apaga as linhas anteriores e recria as da versão correspondente. `app/ponto/services/fechamento.py:1459-1509`, `app/ponto/services/dia_pago.py:354-382` | Ausente da foto. `app/ponto/management/commands/recalcular_fechamento.py:57-71` |
| `DiaPago`, oráculo | Lavra separada por versão desde a competência 10/2026, após sucesso do motor, com savepoint próprio. `app/ponto/services/fechamento.py:1515-1555` | Ausente da foto. `app/ponto/management/commands/recalcular_fechamento.py:57-71` |

A recusa da lavratura diária preserva o estado anterior nos caminhos previstos pelo serviço. Falhas do motor e do oráculo têm tratamento distinto. `app/ponto/services/fechamento.py:1507-1514,1556-1594`

`processados` é o retorno da relavratura em colaboradores processados. Uma contagem positiva não certifica que as duas versões diárias foram lavradas para todos. `app/ponto/services/fechamento.py:1507-1594,1629-1634`

### 2.2. Chamadores diretos do serviço

Censo estático das chamadas nominais fora dos testes em `app/` e `bin/`. Essas chamadas passam pelo serviço, enquanto a foto de O196 pertence ao comando. [nao verificado]

- Tela e folha — `app/ponto/views.py:1280`, `app/folha/views.py:203-204`, `app/folha/management/commands/simular_folha.py:123,130`.
- Reconciliação, folgas e regeneração — `app/chamados/reconciliador.py:1760`, `app/escala/folgas.py:998,1049`, `app/ponto/portas/regen_exportada.py:287`.
- Leituras e provas — `app/ponto/services/diff_frota.py:84,87`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125`, `app/scripts/medir_custo_frota_razao.py:58`.
- Comandos — `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/management/commands/lavrar_dias_pagos.py:108`, `app/ponto/management/commands/plano_b_no_dinheiro.py:110`, `app/ponto/management/commands/folga_que_sumiu.py:70`, `app/ponto/management/commands/apurar_furo_da_exportada.py:111`, `app/ponto/management/commands/diff_reclassificar_partido.py:194`, `app/ponto/management/commands/desvio_o68b.py:94`, `app/ponto/management/commands/diff_calculador.py:128,143`.
- Instrumentos — `bin/r5_idempotencia_frota.py:117`, `bin/diff_o118_col221.py:16`, `bin/ensaio_reversao_o263_sombra.sh:196`.
- Chamadas internas, incluindo leitura, eventos e revisão — `app/ponto/services/fechamento.py:579,586,2277,2357,2402,2444,2516`.

A ampliação da fotografia fica no comando, dispensando migração desses chamadores do serviço. `app/ponto/management/commands/recalcular_fechamento.py:117-135`

### 2.3. Leitores do gravado

| Autoridade | Leitores relevantes ao caminho |
|---|---|
| Mensal | Fechamento na tela, cartão e folha. `app/ponto/views.py:1016-1019,1106,1162-1163`, `app/relatorios/cartao_pela_celula.py:49-65`, `app/folha/export.py:825-834,902-905` |
| Diário | Calendário, espelho, cartão/PDF, API. `app/colaboradores/services/calendario.py:509,872`, `app/ponto/services/espelho.py:464-466`, `app/relatorios/cartao_pela_celula.py:133-134,336,422`, `app/relatorios/pdf_espelho.py:540,565,615`, `app/api/views.py:1430` |
| Diário | Causas da folha, exportação, gestão e autorização de HE, foto de chamados. `app/folha/causas.py:31`, `app/folha/export.py:1270`, `app/ponto/services/gestao_he.py:256`, `app/ponto/services/autorizacao_he_periodo.py:172`, `app/chamados/services/foto_e4b.py:300` |
| Ambas | Porta de exportação confronta mensal, soma diária e espelho. `app/folha/porta_export.py:396-398,603-629` |

### 2.4. Saída impressa e arquivo da porta

O escritor é exclusivamente `Command.handle` no caminho examinado. `app/ponto/management/commands/recalcular_fechamento.py:110-171`

| Saída atual | Unidade/conteúdo |
|---|---|
| `competencia ... N fechamento(s)` | Linhas mensais na foto inicial. |
| `processados=N` | Colaboradores processados pelo serviço. |
| Tabela de rubricas | Soma mensal antes, depois e delta. |
| `fechamentos_mexidos`, `fechamentos_novos` | Comparação das rubricas mensais, com limiar de 0,005 para diferenças. |
| Lista impressa | Até 40 colaboradores com diferenças mensais. |
| `foto=...` | `/app/logs/recalculo/recalculo_MM-AAAA_<timestamp>.json`. |

`app/ponto/management/commands/recalcular_fechamento.py:38,117-171`

O JSON contém `mes`, `ano`, `empresa`, `processados`, `antes` e `depois`, indexados por colaborador. A foto inicial é coletada antes da aplicação e o arquivo é gravado depois dela. Se a gravação falhar, a porta emite aviso após o recálculo. `app/ponto/management/commands/recalcular_fechamento.py:117-151`

**Consumidores encontrados:**

- Teste O208 importa `RUBRICAS` e `foto`. `app/ponto/tests/test_o208_contador_do_recalculo.py:25,60-95`
- Teste da guarda lê a chave JSON `processados`. `app/ponto/tests/test_feriado_guarda_c11n.py:207-214`
- Testes da guarda verificam os rótulos impressos, o caminho da foto e o comportamento do DRY. `app/ponto/tests/test_guarda_10_b.py:69-111`
- Há uso humano documentado para reversões individuais. `app/docs/PENDENTES_RONALD.json:2726`, `app/docs/RELATO-ARQUIVO.md:19000`

Nenhum parser de produção do JSON de `FOTO_DIR` foi localizado na busca estática, coerente com o censo histórico. Consumidores externos à cópia [nao verificado]. `app/docs/RELATO-ARQUIVO.md:191`

## 3. Leis herdadas

| Lei | Aplicação à O196 |
|---|---|
| LEI-AKITA 1 / L-001 | Cura dentro da porta de relavratura, onde nasce a fotografia do ato. `CLAUDE.md:11-13`, `app/docs/LEIS.md:59` |
| LEI-AKITA 2 / L-002 | A fotografia lê os gravados e reutiliza os campos canônicos da lavra. `CLAUDE.md:14-16`, `app/docs/LEIS.md:60` |
| LEI-AKITA 8 / L-003 | Explicitar a unidade de cada contador. Medir na fonte. `CLAUDE.md:29-30`, `app/docs/LEIS.md:61` |
| LEI-AKITA 4 e 5 | Lei existente e RED primeiro. `CLAUDE.md:18-23` |
| L-092 e L-113 | Respeitar a fronteira vigente da regravação e a guarda das competências protegidas. `app/docs/LEIS.md:127,160-161`, `app/docs/CORTES.md:817,1126` |
| L-111 | Sítio que perde o último chamador sai no mesmo ato, com sua lápide. `app/docs/LEIS.md:139`, `app/docs/CORTES.md:519` |
| L-117 e L-123 | Lei nova depende de corte literal. O padrão da cura deve existir no glossário. `app/docs/LEIS.md:140,146` |
| L-110 e L-114 | A fotografia mede o efeito do ato. A certificação do cálculo permanece a bateria pela regra. `app/docs/LEIS.md:138,159` |
| L-105 | Mudança de instrumento tem pouso próprio. `app/docs/LEIS.md:133`, `app/docs/CORTES.md:956` |

A guarda de 09/2026 permanece. A de 10/2026 foi retirada pelo corte aplicável. A fotografia deve representar os vetos efetivos por empresa. `app/ponto/services/fechamento.py:30-54,782-818`, `app/docs/CORTES.md:817,1126`

Tocar o gravado protegido exige o `!` aplicável. `CLAUDE.md:193-196`

## 4. Contrato de entrada

### Fonte e chave

| Tabela | Chave lógica | Campos |
|---|---|---|
| `FechamentoMensal` | Colaborador, mês, ano | `CAMPOS` canônico, excluídas as duas chaves da competência. |
| `DiaPago` | Colaborador, mês, ano, data, tipo, versão | `CAMPOS_DIA` e `CAMPOS_AJUSTE` da própria lavra. |

`app/ponto/models.py:316-328,390-393,490`, `app/ponto/management/commands/aplicar_09_corte_b.py:71-79`, `app/ponto/services/dia_pago.py:33-46`

O ajuste mensal possui `tipo='ajuste'` e data nula. É criado pela lavra mesmo quando seus valores são zero. `app/ponto/services/dia_pago.py:367-382`

### Unidades

| Unidade | Campos |
|---|---|
| Horas | `horas_trabalhadas`, `horas_noturnas`, `horas_extras_50`, `horas_extras_50_noturna`, `horas_extras_100`, `horas_extras_100_feriado`, `horas_extras_100_noturna`, `horas_folga_trabalhada`, `horas_atraso`, `horas_saida_antecipada`, `horas_falta`, `horas_intra_indenizada`. |
| Horas, ajuste | `horas_reflexo_dsr`, `saldo_banco_horas`. |
| Minutos | `minutos_previstos`, `minutos_abonados`, `minutos_realizados`. |
| Contagem mensal | `turnos_abertos`, `dias_incertos`, `dias_previstos`, `semanas_dsr_ok`, `semanas_dsr_perdido`, `inconsistencias`. |
| Horas, total mensal adicional | `horas_extras`. |

`app/ponto/services/dia_pago.py:33-46`, `app/ponto/models.py:417-451,470-474`, `app/ponto/management/commands/aplicar_09_corte_b.py:71-79`

As subclasses de HE noturna e de feriado já integram seus totais correspondentes. Cada rubrica deve ter sua própria soma. `app/colaboradores/services/calendario.py:868-875`

### Universo

- **Escrita:** `universo_da_competencia` é a autoridade atual. Inclui não desligados e desligados cuja demissão alcança o início da janela da respectiva empresa. A demissão nula exclui o desligado. `app/ponto/services/fechamento.py:511-572`
- **Versões:** fotografar motor e oráculo individualmente, inclusive quando uma versão não possuir linha. `app/ponto/services/dia_pago.py:354-382`
- **Empresa:** a foto atual filtra pela empresa do colaborador quando informada. Aplicar o mesmo recorte à foto diária. `app/ponto/management/commands/recalcular_fechamento.py:59-62`
- **`--colabs`:** o comando restringe a escrita por IDs, mantendo hoje a foto de toda a competência dentro do recorte de empresa. Proponho conservar esse alcance da foto, declarar sua unidade e registrar os IDs solicitados no JSON. Isso permite conferir alterações indevidas fora da lista. `app/ponto/management/commands/recalcular_fechamento.py:89-98,112-134`
- **Exclusões:** ignorar PK recriada e carimbo temporal da lavratura na comparação lógica. Preservar a distinção entre linha ausente e linha existente zerada. Identificar ajustes separadamente. `app/ponto/services/dia_pago.py:354-382`

### Medida disponível

Dados históricos fornecidos em x_1 e x_2:

| Competência 10, 05/10 | Antes | Depois | Saldo de linhas |
|---|---:|---:|---:|
| Motor | 10.720 | 10.759 | +39 |
| Oráculo | 7.703 | 9.221 | +1.518 |
| Total diário | 18.423 | 19.980 | +1.557 |

`app/docs/BACKLOG.md:1663`

O saldo de linhas permite medir a diferença de cardinalidade. Inclusões, exclusões e alterações individualizadas, bem como os minutos afetados, [nao verificado].

O mesmo dado registra 572 fechamentos, 568 elegíveis, zero elegível sem fechamento e quatro fechamentos de não elegíveis. São dois universos diferentes. `app/docs/BACKLOG.md:1663`

Em 13/12, na sombra, a medida foi de 22.288 linhas diárias, 597 colaboradores com linha diária e 625 colaboradores na foto mensal. `app/docs/RELATO.md:8996`, anexo x_2

**Escala:** os totais históricos de 05/10 correspondem a 38.403 linhas diárias lidas entre as duas fotografias. Com a cardinalidade da sombra constante, seriam aproximadamente 44.576 linhas diárias, além das mensais. Tempo, memória e tamanho do JSON [nao verificado]. `app/docs/BACKLOG.md:1663`, `app/docs/RELATO.md:8996`

Proposta de custo mínimo: uma leitura em lote por tabela e instante, reaproveitando as linhas carregadas para os contadores, somas e arquivo. A foto mensal já segue essa forma. `app/ponto/management/commands/recalcular_fechamento.py:57-71`

## 5. Contrato da foto diária

### Reutilização disponível

| Função ou constante | Decisão |
|---|---|
| `CAMPOS_DIA`, `CAMPOS_AJUSTE` | Reutilizar integralmente. São os campos da lavra. `app/ponto/services/dia_pago.py:33-46,354-382` |
| `rubricas_do_dia` | Existe e lê uma linha gravada. Seu recorte de apresentação deixa de fora campos necessários à fotografia completa. `app/ponto/services/dia_pago.py:994-1021` |
| `soma_da_competencia` | Soma canônica existente das rubricas e ajustes de um colaborador por versão. Referência para conferência. `app/ponto/services/dia_pago.py:621-640` |
| `linhas_do_periodo`, `soma_do_periodo` | Leitores por intervalo civil. O recorte é diferente do universo mensal com ajustes. `app/ponto/services/dia_pago.py:836-874,917-940` |

A leitura mais curta é fotografar o lote da competência pelos campos já definidos na lavra. `app/ponto/services/dia_pago.py:33-46,354-382`

### Saída esperada

Para cada versão, motor e oráculo:

- Quantidade de linhas antes e depois, incluídas, apagadas e mudadas pela chave lógica.
- Soma antes, depois e delta de cada rubrica, nas unidades originais.
- No JSON, duas fotografias completas por colaborador, data e tipo, com identificação da versão e ajustes mensais separados.

Contrato proposto a partir da identidade e campos do gravado. `app/ponto/models.py:316-397`, `app/ponto/services/dia_pago.py:33-46,354-382`

A inclusão e a exclusão são diferenças de presença da chave. A alteração é diferença de conteúdo de uma chave presente nos dois instantes. A comparação das rubricas deve ainda distinguir mudanças em `furo_apurado` e `detalhe` que afetam leitores, sem lhes atribuir uma soma financeira. `app/ponto/models.py:358-384`, `app/ponto/services/dia_pago.py:951-991`

Preservar o contrato mensal existente do JSON, em particular `antes`, `depois` e `processados`, e acrescentar a parte diária. `app/ponto/management/commands/recalcular_fechamento.py:144-146`, `app/ponto/tests/test_feriado_guarda_c11n.py:213`

A saída deve dizer expressamente **colaboradores processados**, **linhas mensais fotografadas** e **linhas de DiaPago por versão**. `CLAUDE.md:29-30`

## 6. Matriz RED

Casos a construir pela porta real, com fixtures controladas. Execução dos RED nesta leitura [nao verificado].

| Caso | Resultado exigido | Base |
|---|---|---|
| Mudou somente o dia | Duas linhas da mesma pessoa podem trocar minutos mantendo a soma mensal. Mensal com zero mexidos, diário indicando as duas alterações e seus deltas. | `app/ponto/management/commands/recalcular_fechamento.py:57-71`, `app/ponto/services/dia_pago.py:354-382` |
| Mudou somente o oráculo | Motor e mensal sem diferenças. Alteração aparece no oráculo. | `app/ponto/services/fechamento.py:1536-1554` |
| Mudou somente o mês | Foto mensal acusa alteração. Diário com zero mudanças. | `app/ponto/tests/test_o208_contador_do_recalculo.py:60-95` |
| Nada mudou | Zero diferenças lógicas, inclusive após apagar e recriar linhas com valores idênticos. | `app/ponto/services/dia_pago.py:354-382` |
| Linha apagada | Uma exclusão apenas na versão correspondente, inclusive se a linha valia zero. Delta da rubrica reproduz a remoção. | `app/ponto/services/dia_pago.py:359-382` |
| Linha nova | Uma inclusão, inclusive se os valores são zero. | `app/ponto/services/dia_pago.py:367-382` |
| Ajuste mensal | Ajuste identificado por tipo, separado das datas de dia. | `app/ponto/models.py:316-328`, `app/ponto/services/dia_pago.py:367-382` |
| `--empresa` | Linhas de outra empresa fora da foto e da escrita. | `app/ponto/management/commands/recalcular_fechamento.py:59-62,130-132` |
| `--colabs` | Alterações aparecem nos IDs autorizados. Colaborador fora da lista permanece igual nas duas fotos. JSON identifica a lista solicitada. | `app/ponto/management/commands/recalcular_fechamento.py:89-98,112-134` |
| Não elegível com fechamento | Conta na fotografia do gravado, com zero alteração pela escrita. Contador de processados conserva sua própria unidade. | `app/ponto/services/fechamento.py:511-572`, `app/ponto/management/commands/recalcular_fechamento.py:59-71` |
| DRY | Mostra estado das duas tabelas, sem chamar escritor, sem arquivo de apply e com o vigia existente. | `app/ponto/management/commands/recalcular_fechamento.py:117-126` |
| Competência guardada | Empresa efetivamente protegida mantém mensal e diário. A saída registra o veto; empresa sem exportação segue o comportamento vigente. | `app/ponto/services/fechamento.py:782-818,1124-1156`, `app/ponto/tests/test_feriado_guarda_c11n.py:207-214` |

**RED de origem:** apply que move exclusivamente `DiaPago` aparece hoje com diferença mensal zero e sem qualquer contador diário. `app/ponto/management/commands/recalcular_fechamento.py:133-171`

Caso individual de produção com pessoa, data e minutos [nao verificado].

## 7. Arquivos e obras vivas

### Arquivos previstos

| Volta | Arquivo | Entrega |
|---|---|---|
| 1 | `app/ponto/management/commands/recalcular_fechamento.py` | Foto diária, contadores identificados e extensão do JSON. |
| 1 | `app/ponto/tests/test_o208_contador_do_recalculo.py` | RED da foto exclusivamente diária e casos da matriz. |
| 2 | `bin/snapshot_relavratura_10_2026.py` | Consumir a leitura da fotografia da porta, preservando seu contrato de reversão prévia. |

Escopo fundamentado em `app/ponto/management/commands/recalcular_fechamento.py:57-171`, `app/ponto/tests/test_o208_contador_do_recalculo.py:25,60-95`, `bin/snapshot_relavratura_10_2026.py:20-64`.

### Convivência

| Obra | Interseção |
|---|---|
| ORDEM-CADASTRO-CELULA | K1 viva. Fechamento/publicador registrado em saldo. O196 pode ficar na fotografia. `app/docs/BACKLOG.md:2232`, `app/docs/RELATO.md:1435` |
| DIA-DA-BATIDA-JUIZ-UNICO | Trabalha nos caminhos de `dia_pago.py` e

[truncado em 20000 de 24606 caracteres]

## 23/12 16:27 · sessao cb96fd68a29c · - · - · origem=Ronald (tmux)

**Censo da porta O196**

- Comando chamado por `aplicar_janela_he_total.py:137-146`, por empresa. `aplicar_col900.py:252` instrui sua execução pelo operador. `bin/snapshot_o263_comp10.py:173-189` imprime o comando com escopo congelado.
- Tela chama diretamente o serviço por POST, com permissão `editar_folha`, e apresenta quantidade de colaboradores processados. `app/ponto/views.py:1254-1281`, `app/templates/ponto/fechamento.html:102-111,204-211`.
- Comando sem cron próprio. Relavratura automática ocorre por evento, inclusive pelas células produzidas pelo cron das 05:50. `app/config/crons.py:1239-1248`.
- Frequência comprovada no RELATO de dezembro: quatro aplicações em 05/12 e uma em 22/12. `app/docs/RELATO.md:11619-11620,1675`. Frequência total [nao verificado]. O censo histórico da tela apresentou zero uso em 18/09. `app/docs/CENSO_PORTAS.md:1-5,100`.

**Consumidores da saída**

- Operadores comparam o resultado com o DIFF autorizado e decidem manter ou reverter. `app/docs/PENDENTES_RONALD.json:3043-3050`.
- Fotos mensais serviram como referência para reversão manual por colaborador. `app/docs/PENDENTES_RONALD.json:2726`, `app/docs/RELATO-ARQUIVO.md:19000`.
- Nenhum parser de produção da `FOTO_DIR` localizado, coerente com censo histórico. `app/docs/RELATO-ARQUIVO.md:191`. Existe leitor automatizado em teste que consome a chave `processados` do JSON e compara FM e DP antes/depois. `app/ponto/tests/test_feriado_guarda_c11n.py:207-214`.

**Script avulso**

- `bin/snapshot_relavratura_10_2026.py:17-70` captura antes do apply, com competência fixa, mensal e exclusivamente DP motor.
- Seu arquivo possui leitor executável em `bin/restore_relavratura_10_2026.py:31-87`, comprovado em DRY com 10.684 linhas. `app/docs/RELATO-ARQUIVO.md:24761-24770`.
- O instrumento O263 mais recente fotografa ambas as versões e aplica filtros pelo universo da competência. `bin/snapshot_o263_comp10.py:97-109,124-155`. Tem formato e restaurador próprios. `bin/restore_o263_comp10.py:179-205`.
- A eliminação pela L-111 exige fechar o uso do snapshot prévio e o consumidor legado. Ausência de uso contemporâneo ou substituição integral pelo O263 [nao verificado]. A foto da CLI gravada depois do ato não satisfaz sozinha a condição de reversão prévia. `app/docs/RELATO-ARQUIVO.md:635`.

## 23/12 16:26 · sessao 98f54b85b39c · - · - · origem=Ronald (tmux)

### Leis e convivência

- **Origem da cura:** ampliação da foto dentro da porta existente, conforme LEI-AKITA 1, 2 e 8 (`CLAUDE.md:11,14,29`, `app/docs/LEIS.md:59-61`). A foto lê os valores persistidos por cada escritor.
- **Padrão:** `CQRS com projecoes reconstruiveis`, que nomeia expressamente `DiaPago` e `FechamentoMensal` (`app/docs/GLOSSARIO.md:25`, `app/docs/LEIS.md:144,146`).
- **Guarda:** L-113 prevalece fora da `GUARDA_COMPETENCIA`. A competência 09 permanece protegida. As competências 10 e 11 seguem as autorizações vigentes, inclusive a emenda da regravação da 11 (`app/docs/LEIS.md:127,160-161`, `app/docs/CORTES.md:817,1126,1293-1299`).
- **Script órfão:** L-111 exige remoção no ato após migração do último chamador. Mudança de instrumento tem pouso próprio conforme L-105 (`app/docs/LEIS.md:133,139`, `app/docs/CORTES.md:519,956`).
- **Teto:** duas voltas, reduzindo ou encerrando se esgotadas. Se a obra dependesse de juiz ainda em unificação, seria fatia da dona (`app/docs/CORTES.md:920,979`).

### Arquivos e obras vivas

| Obra | Convivência |
|---|---|
| ORDEM-CADASTRO-CELULA | Fatias 1 e 2 encerradas sem pouso. K1 viva, fechamento/publicador em saldo (`app/docs/BACKLOG.md:2232`, `app/docs/RELATO.md:1435`). |
| DIA-DA-BATIDA-JUIZ-UNICO | Consome a lavra e possui intervenções em `dia_pago.py` e `fechamento.py`. Concentrar O196 na fotografia (`app/docs/RELATO.md:1748,1753`). |
| O121 | Fatias 2 e 3 pendentes. Fatia 4 encerrada, desenho C em saldo (`app/docs/BACKLOG.md:1414-1417`). |
| V3-BATERIA | Casos de cálculo pela regra, fora do RED específico da fotografia (`app/docs/BACKLOG.md:1779`, `app/docs/LEIS.md:138,159`). |
| PIRAMIDE | Guarda e mapa em obra. Leitura direta da autoridade permitida quando responde à pergunta inteira sem recalcular (`app/docs/BACKLOG.md:2421`, `app/docs/CORTES.md:928`). |

PAR e FOLHA-ONLINE encerradas sem pouso (`app/docs/BACKLOG.md:2195,2654`), liberando a disputa histórica por `recalcular_fechamento.py` (`app/docs/RELATO.md:6326,6370`). Conflitos concretos com diffs das cópias de obras vivas [nao verificado].

O teste existente `app/ponto/tests/test_o208_contador_do_recalculo.py:25,60,71,84` importa `RUBRICAS` e `foto`. O teste de escopo já cobre seleção todo/nominal/vazia/empresa (`app/ponto/tests/test_fechamento_escopo_colabs.py:54-70`).

**Perguntas de lei: 0.** As leis vigentes respondem ao recorte de fotografia, sem criação de autoridade. Qualquer apply protegido conserva a exigência de aval literal (`app/docs/LEIS.md:59-62,69,140,160-161`).

## 23/12 16:25 · sessao ca89abd577cc · - · - · origem=Ronald (tmux)

Leitura concluída. O contrato deve reaproveitar `CAMPOS_DIA` e `CAMPOS_AJUSTE`, comparar as chaves naturais de ambas as versões e manter as unidades originais. `rubricas_do_dia` oferece um recorte de apresentação e deixa campos lavrados de fora. (`app/ponto/services/dia_pago.py:33-46,354-382,994-1021`).

A fotografia precisa distinguir colaboradores processados, linhas mensais e linhas diárias, inclusive as recusas da lavra e os vetos da guarda. (`app/ponto/services/fechamento.py:1124-1156,1507-1594,1631-1634`).

As citações e o contrato detalhado foram enviados ao agente principal. Nenhuma alteração de arquivo foi realizada.

## 23/12 16:25 · sessao 3dd2b53a5fe1 · O121 · leitura · origem=Code

RESUMO: achado | proximo: rodar sonda no tenant | onde: app/docs/CORTES.md:548

**x_1:** 11 pessoas na competência 11 e 16 na 12. O critério `valores_do_gravado != None` comprova existência do mensal, inclusive se todos os valores estiverem zerados. (Anexo `x_1_medida.txt:2-3`, `app/ponto/portas/regen_exportada.py:77-84`.)

### 1. Saída do universo

| Caminho | Resultado |
|---|---|
| Desligamento anterior à janela | Exclusão legítima. `app/ponto/services/fechamento.py:557-573` |
| Desligado com demissão nula | Exclusão legada. Legitimidade do cadastro [nao verificado]. `app/ponto/services/fechamento.py:540` |
| Vínculo encerrado | Isoladamente, permanece no universo. `app/colaboradores/services/vinculo.py:917-942` |
| Empresa trocada ou corte alterado | Pode alterar a elegibilidade do desligado pela janela da empresa atual. `app/ponto/services/fechamento.py:561-572` |
| Cadastro apagado | O mensal protege o colaborador contra exclusão (`PROTECT`). `app/ponto/models.py:410-412` |

Demissão dentro ou depois da janela mantém a pessoa no universo. Motivo histórico de cada ID [nao verificado]. `app/ponto/services/fechamento.py:561-573`.

### 2. TXT

**Quem permanece fora do universo fica fora do TXT efetivamente gerado.**

- Tela → prévia → `dias_que_seguram` → `classificar_export` sobre o gravado. `app/templates/folha/exportar.html:30`, `app/folha/views.py:339-376`, `app/folha/fora_da_folha.py:151`.
- POST → `gerar_dominio_txt` → `recalcular_fechamento_mes(somente_leitura=True)` → `classificar_export` → `montar_linhas_export` → `validar_layout_dominio` → `conteudo_do_txt` → `ExportacaoDominio.registrar` → download. `app/folha/urls.py:21`, `app/folha/views.py:201-319`.
- Existem guardas de autorização, integração, prontidão da porta, existência de mensal, linhas emitíveis e layout. Há aviso de reexportação e retenções. Guarda específica para x_1 [nao verificado]. `app/folha/views.py:127-196,262-319`.
- A prévia pode identificar demissões anteriores ou dentro da janela como `rescisao_modulo_proprio`. `app/folha/export.py:54-61,987-992`.

### 3. Relavratura e consumidores

O valor fica parado enquanto a pessoa estiver fora. O escritor restringe inclusive chamadas individuais pelo universo. Batidas e alterações de células podem disparar relavratura. Justificativas também podem invalidar o carimbo. `app/ponto/services/fechamento.py:758-762,2357-2365`, `app/ponto/registro_batida.py:276-285`, `app/ponto/portas/celula.py:596-606`, `app/ponto/services/justificativa.py:452-456`.

O escritor canônico é `recalcular_fechamento_mes`. Existem também restauração e operações de carimbo. `app/ponto/services/fechamento.py:1423,1646-1698,1765-1776`.

Leitores adicionais encontrados incluem:

- Saldo de rescisão. `app/folha/services/rescisao.py:71-86`.
- Relatórios de horas e inconsistências. `app/relatorios/views.py:76,147`.
- Detalhe 360, inteligência e ranking HE. `app/colaboradores/services/detalhe.py:115`, `app/inteligencia/resumo.py:36`, `app/folha/services/ranking_he.py:111`.
- Comparação do cartão e retrato de dias pagos. `app/relatorios/cartao_pela_celula.py:241`, `app/ponto/services/dia_pago.py:532`.

### 4. Lei viva

**Existe corte expresso:** desligado com demissão anterior à janela deve ter a linha aposentada, com `status=encerrado` e `derivado_em=NULL`. `app/docs/CORTES.md:548`.

A implementação ainda apresenta somente os status aberto, aprovado e exportado. `app/ponto/models.py:403-415`.

Para outras causas de exclusão, **lei falta** [nao verificado]. Candidatas lidas: L-113 (`app/docs/LEIS.md:160-161`), O50 (`app/docs/CORTES.md:939-944`) e O121 (`app/docs/CORTES.md:996-1005`).

### 5. Saídas existentes

- **Pago × devido:** comando avulso para competência entregue. Ausência de cálculo cai em `sem_devido`, imprime o motivo e fica sem pauta gravada. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:111-141,163-172`.
- **Tela de fechamento:** omite x_1 pelo próprio universo. `app/ponto/views.py:1141-1165`.
- **Vigia de projeções vencidas:** alcança o resíduo se `derivado_em=NULL`. `app/ponto/services/fechamento.py:2188-2241`.
- **Porta pré-TXT:** mede gravado/lavratura inclusive de pessoas excluídas do TXT, mas essas divergências ficam fora do contador bloqueante. `app/folha/porta_export.py:719-752`.

Cobertura dos IDs pelas listas ao DP e execução efetiva dessas verificações [nao verificado].

### 6. Sonda

Executar no shell já posicionado no tenant. `None` representa ausência de apuração. Os minutos usam o mapeamento vigente das rubricas, com a falta integral convertida de `horas_falta`, pois o TXT a emite em dias. `app/folha/export.py:388-475,825-859,1156-1163`, `app/ponto/models.py:432`.

Tempo efetivo [nao verificado]. A sonda tem limite de execução de 150 segundos e timeout SQL.

```python
import signal
import traceback
from django.db import connection, transaction

from colaboradores.models import Colaborador
from colaboradores.services.desligamento import esta_desligado
from ponto.models import FechamentoMensal
from ponto.janelas import janela_fechamento
from ponto.services.fechamento import (
    universo_da_competencia,
    recalcular_fechamento_mes,
)
from folha.export import (
    competencia_entregue,
    classificar_export,
    montar_linhas_export,
    eventos_do_fechamento_da_competencia,
    _rubricas_map,
)

IDS = {
    11: [41, 510, 667, 746, 832, 929, 939, 946, 951, 963, 997],
    12: [270, 292, 518, 569, 638, 723, 746, 909, 921, 946,
         951, 963, 967, 1022, 1023, 1033],
}
ANO = 2026


class PrazoSonda(BaseException):
    pass


def timeout(*_):
    raise PrazoSonda()


def minutos(fechamento, rubricas):
    if fechamento is None:
        return None
    eventos = eventos_do_fechamento_da_competencia(fechamento)
    eventos = list(eventos) + [('falta_diurna', fechamento.horas_falta)]
    totais = {}
    for evento, horas in eventos:
        rubrica = rubricas.get(evento)
        codigo = rubrica.codigo_fopag.zfill(4) if rubrica else (
            'sem_rubrica/' + evento
        )
        totais[codigo] = totais.get(codigo, 0) + float(horas or 0) * 60
    return {k: round(v, 2) for k, v in totais.items()}


def sonda():
    if connection.schema_name == 'public' or connection.in_atomic_block:
        raise RuntimeError('Exige schema tenant e transacao propria')

    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = '12s'")

        for mes, ids in IDS.items():
            pessoas = Colaborador.objects.filter(
                pk__in=ids
            ).select_related('empresa').in_bulk()

            gravados = {
                f.colaborador_id: f
                for f in FechamentoMensal.objects.filter(
                    mes=mes, ano=ANO, colaborador_id__in=ids
                ).select_related('colaborador__empresa')
            }

            dentro = set(universo_da_competencia(mes, ANO).filter(
                pk__in=ids
            ).values_list('pk', flat=True))

            opcoes = dict(
                colaborador_ids=ids, somente_leitura=True,
                retornar_objeto=True, propagar_falha=True,
            )

            devido = recalcular_fechamento_mes(
                mes, ANO, calcular_devido=True, **opcoes
            )
            lido_txt = recalcular_fechamento_mes(mes, ANO, **opcoes)

            for cid in ids:
                c = pessoas[cid]
                emp = c.empresa
                g = gravados.get(cid)
                inicio, _ = janela_fechamento(mes, ANO, emp)

                if cid in dentro:
                    motivo = 'no_universo_hoje'
                elif esta_desligado(c) and c.data_demissao is None:
                    motivo = 'desligado:data_demissao_nula'
                elif esta_desligado(c) and c.data_demissao < inicio:
                    motivo = 'desligado:data_demissao_antes_inicio'
                else:
                    motivo = '[nao verificado]'

                f = lido_txt.get(cid)
                fechs = [f] if f is not None else []
                abertos = {}
                if g is not None and g.status in ('aberto', 'aprovado'):
                    abertos[cid] = g.turnos_abertos

                itens = classificar_export(
                    emp, mes, ANO, fechamentos=fechs,
                    abertos_gravados=abertos,
                )
                linhas, entra = montar_linhas_export(
                    emp, mes, ANO, itens=itens, fechamentos=fechs,
                )
                rubricas = _rubricas_map(emp)

                print(dict(
                    comp=mes,
                    id=cid,
                    motivo=motivo,
                    empresa_exportada='sim' if competencia_entregue(
                        emp.pk, mes, ANO
                    ) else 'nao',
                    minutos_gravados=minutos(g, rubricas),
                    minutos_hoje=minutos(devido.get(cid), rubricas),
                    elegivel_txt=cid in entra,
                    incluido_txt=bool(linhas),
                ), flush=True)

        transaction.set_rollback(True)


anterior = signal.signal(signal.SIGALRM, timeout)
signal.alarm(150)

try:
    sonda()
except BaseException as erro:
    atual = erro
    while atual is not None:
        for quadro in traceback.extract_tb(atual.__traceback__):
            print('ERRO', type(atual).__name__,
                  quadro.filename, quadro.lineno, flush=True)
        atual = atual.__cause__
    raise SystemExit(1) from None
finally:
    signal.alarm(0)
    signal.signal(signal.SIGALRM, anterior)

print("FIM OK")
```

Limitação da função real: existem capturas internas na montagem da grade que convertem exceções em campos nulos, mesmo com `propagar_falha=True`. Para os IDs que continuarem fora do universo, esse laço sequer executa. `app/ponto/services/fechamento.py:758-762,1359-1378`.

## 23/12 16:23 · sessao 4c1bb9fbc46a · ENTRADA-LOTE4-2312 · leitura · origem=Code

RESUMO: achado | proximo: O196 — completar a foto da porta de relavratura | onde: app/ponto/management/commands/recalcular_fechamento.py:57

## Critério de entrada

A ordem vigente exige medida pela função real, saída existente antes de obra nova, absorção pela dona do juiz e teto de voltas. Abaixo de 10 colaboradores, sem dinheiro errado já exportado, a saída é cadastro ou DP. `CLAUDE.md:255-283`

Os tetos abaixo são propostas de escopo. Nenhuma execução em banco foi realizada. Os números atuais de produção ficam [nao verificado].

## 1. O200 — PINO-GEO-LE-O-JUIZ

- **(0) Fechada.** Pousou em 08/10, commit `6c53bc46`, incluindo o complemento raio-zero. Baixa registrada em 07/12. `app/docs/BACKLOG.md:1667`
- **(1) Já faz.** `_geo_do_pino` consome `classificar_posicao`, a mesma autoridade usada pelo geofence. O cadastro recusa raio não positivo e o vigia conta raios inválidos. `app/colaboradores/views.py:2667-2700`, `:884-891`, `app/ponto/services/geofence.py:95-123`, `:169-206`, `app/colaboradores/services/geofence_raios.py:35-75`
- **(2) Medida.** Em 08/10, 320 de 25.539 batidas retiradas do vermelho, contador de 54 para 48 e zero postos inválidos de 226. Colabs, dias e minutos por competência [nao medido]. Sonda mínima: executar o classificador puro sobre as batidas, confrontar com `_geo_do_pino` e agrupar divergências por competência, colab e dia. Cruzar com as rubricas de `DiaPago` para verificar eventual efeito financeiro. `app/docs/BACKLOG.md:1667`, `app/ponto/services/dia_pago.py:994`
- **(3-4) Saída.** Cadastro e vigia já existentes. Lei do leitor único satisfeita. Dependência de outra obra viva [nao verificado]. `app/docs/LEIS.md:59-60`, `app/docs/CORTES.md:560`
- **(5) Apetite.** Zero voltas. Os testes já cobrem o caso original, raio inválido e vermelho legítimo. `app/colaboradores/tests/test_o200_pino_geo_le_o_juiz.py:128`, `:181`, `:204`, `:246`, `:303`

## 2. O196 — FOTO DA RELAVRATURA

- **(0) Viva.** A ENTRADA de 13/12 confirmou expressamente que é obra. Em 17/12 ainda aguardava a PAR liberar `dia_pago.py`. A PAR encerrou sem pouso posteriormente. `app/docs/RELATO.md:8996`, `:13501`, `app/docs/BACKLOG.md:2195`
- **(1) Defeito permanece.** `foto()` lê somente `FechamentoMensal`. O mesmo comando chama a relavratura que escreve também `DiaPago` motor e oráculo. Uma alteração exclusivamente diária fica invisível na foto. `app/ponto/management/commands/recalcular_fechamento.py:57-71`, `:117-135`, `app/ponto/services/fechamento.py:1460-1472`, `:1536-1554`, `app/ponto/services/dia_pago.py:359-382`
- **(2) Medida.** Em 05/10, competência 10, motor 10.720 → 10.759 linhas, oráculo 7.703 → 9.221 linhas e 387 → 463 colabs. O universo mensal tinha 572 fechamentos para 568 elegíveis, com zero elegíveis perdidos. Em 13/12, na sombra, 597 colabs com linha diária, 625 na mensal e 22.288 linhas de dia fora da foto. Dias efetivamente modificados e minutos [nao medido]. `app/docs/BACKLOG.md:1663`, `app/docs/RELATO.md:8996`
- **Sonda mínima.** Ler `universo_da_competencia`, `foto()` e as duas versões de `DiaPago`. Comparar fotos históricas disponíveis por colab, data, tipo e versão, contando inclusões, exclusões e diferenças de minutos por rubrica. Ajustes mensais ficam identificados separadamente. `app/ponto/services/fechamento.py:511`, `:548-573`, `app/ponto/services/dia_pago.py:33-43`
- **(3-4) Saída.** A cura cabe dentro da própria porta existente. O O121 e a DIA-DA-BATIDA consomem o resultado da lavra. A ampliação da foto pode ser feita sem alterar essa lavra. `bin/snapshot_relavratura_10_2026.py:5-8`, `app/docs/BACKLOG.md:1414`, `:1943`
- **(5) Apetite.** Duas voltas propostas. Primeira para fotografia, unidades dos contadores e RED de mudança exclusivamente diária. Segunda para migrar o consumidor do snapshot e conferir. Arquivos `recalcular_fechamento.py`, `bin/snapshot_relavratura_10_2026.py` e teste da porta. A mudança dispensa alteração do motor e do gravado. Apply que toque exportada exige o `!` aplicável. `CLAUDE.md:193-196`, `:277-281`

## 3. O136 — DISPATCH DO TURNO PARTIDO

- **(0-1) Viva, com defeito presente.** `get_motor` consulta `eh_turno_partido` quando o rótulo já indica partido. O sentido inverso permanece sujeito a `MOTOR_POR_BASE`. A geometria deveria mandar nos dois sentidos pela L-091. `app/docs/BACKLOG.md:1601`, `app/ponto/motor_calculo_v2.py:4089-4143`, `app/escala/servico_jornada.py:130-164`, `app/docs/LEIS.md:126`
- **(2) Medida.** Em 03/10, 341 templates examinados. Sentido A corrigido em 37 templates, com 26 vínculos ativos. Sentido B, dois templates e dois colabs ativos. Dias e minutos desse sentido B, inclusive erro no TXT vigente [nao medido]. `app/docs/BACKLOG.md:1601`
- **Sonda mínima.** Comparar `_eh_partido_do_tipo` e a classe devolvida por `get_motor` em todos os templates. Para os divergentes, localizar `vinculo_do_dia` por competência e apurar o contrafactual em memória, com diferença por rubrica contra o gravado. `app/escala/alimentacao.py:240`, `app/ponto/services/fechamento.py:654-700`
- **(3-4) Saída.** Lista ao DP e caso na V3 pelo alcance conhecido. Se a nova medida justificar construção, cabe na PIRAMIDE-DOS-JUIZES, camada dos consumidores da autoridade existente. `CLAUDE.md:268-275`, `app/core/juizes.py:230`, `app/docs/BACKLOG.md:2421`
- **(5) Apetite.** Uma volta de sonda. Eventual cura estrutural em duas voltas propostas, alterando `motor_calculo_v2.py` e testes do dispatch. Exige `!` do Ronald. `CLAUDE.md:123`, `:193-196` [nao verificado]

## 4. O178 — PAUTA DO DP SEM PRAZO

- **(0) Não abre.** Decisão de 13/12 registrou dois colaboradores sem pauta e zero pautas sem prazo na cópia de ensaio. A O143 pousou em 14/12 com lista do admin e prazo para cadastro sem vínculo. `app/docs/BACKLOG.md:1645`, `:1611`, `app/docs/RELATO.md:10602`
- **(1) Parcial.** Existe o encaminhamento de divergências, mas a porta geral ainda admite criação de pauta sem prazo. A correção específica da O143 não prova cobertura universal. `app/ponto/services/pautas_dos_discordantes.py:147-214`, `app/pautas/services.py:176-177`
- **(2) Medida.** Em 04/10, sete pautas do col882 sem leitura, conclusão ou prazo, dentro de 759 abertas de 957. Em 13/12, dois colabs sem pauta. Minutos por competência [nao medido]. `app/docs/BACKLOG.md:1645`
- **Sonda mínima.** Usar `dono_da_divergencia` e `sincronizar(apply=False)` para confrontar BATIDA e CADASTRO com as pautas vivas, prazo, leitura e dias alcançados. Cruzar esses dias com `DiaPago` e TXT vigente. `app/ponto/management/commands/e6_oraculo.py:54`, `app/ponto/services/pautas_dos_discordantes.py:56-134`, `:147-214`, `app/pautas/models.py:76-93`
- **(3-4) Saída.** Lista ao DP, aproveitando O143 e a lista única da DIA-DA-BATIDA. A L-099 já determina o dono. A L-062 trata do silêncio de emissores, mas não fixa prazo geral de toda pauta. **Lei falta** para impor um prazo universal, caso se queira ampliar esse escopo. `app/docs/LEIS.md:98`, `:124`, `app/docs/CORTES.md:1502-1512`
- **(5) Apetite.** Zero voltas de construção agora. Uma sonda. Eventual ampliação alcançaria o escritor existente `pautas_dos_discordantes.py`, `pautas/services.py` e testes. `CLAUDE.md:263-275`

## 5. O79 — SELO DE FALTA × FURO

- **(0) Viva.** O selo permanece parcial. `app/docs/BACKLOG.md:1578`, `app/docs/LEIS.md:122`
- **(1) Parcial.** O motor distingue faltas injustificadas, enquanto a lavra usa `datas_falta` para transportar furos. O desconto efetivo tem catálogo próprio. Existe caso AUS-05 com perda de furo apurado, marcado como skip. `app/ponto/motor_calculo_v2.py:3000-3047`, `app/ponto/services/fechamento.py:1159-1163`, `app/folha/export.py:125-143`, `app/ponto/tests/test_inventario_ausencia.py:105-144`, `app/docs/FILA.md:25`
- **(2) Medida.** O RED sintético está documentado. Colabs, dias e minutos de produção [nao medido]. `app/docs/RELATO.md:12745`
- **Sonda mínima.** Censo AST de consumidores de `dias_falta`, `datas_falta` e `furo_apurado`. Por competência, confrontar `coletar_furos`, `datas_em_aberto_de`, falta decidida e rubricas de `DiaPago` e TXT, agrupando divergências por dia e pessoa. `app/ponto/services/fechamento.py:654-700`, `app/ponto/services/dia_decidido.py:276-354`, `app/folha/export.py:169-184`
- **(3-4) Saída.** FATIA DE V3-BATERIA para o selo do conceito. Leitor paralelo confirmado pertence à PIRAMIDE. A DIA-DA-BATIDA participa quando a divergência depende da atribuição do turno aberto ao dia. L-039 e L-088 já respondem a regra. `app/docs/BACKLOG.md:1779`, `:2421`, `app/docs/LEIS.md:89`, `:122`, `app/ponto/services/dia_decidido.py:347-354`
- **(5) Apetite.** Uma volta proposta de testes e censo. Arquivos `test_inventario_ausencia.py`, bateria V3 e selo AST. Eventual cura de motor ou gravado exportado exige `!`. `CLAUDE.md:193-196` [nao verificado]

## 6. O235 — BO-WIZARD-DIZ-O-QUE-GRAVA

- **(0) Fechada.** No ar em 13/12 às 15:39, `59562219b`. Inteira de 20.101 testes, RC zero, com smoke de leitura nas duas cascas. `app/docs/BACKLOG.md:1685`, `app/docs/RELATO.md:9663`, `:9667`
- **(1) Já faz.** O wizard explica vazio na criação, preservação na edição, zero sujeito à validação e o comportamento dos horários próprios. A porta `salvar_tipo` preserva essa semântica. `app/templates/escala/wizard_tipo_escala.html:99`, `:112`, `:443-460`, `app/escala/services/cadastro_tipo.py:240-248`, `:265-270`
- **(2) Medida.** Em 10/10, 355 tipos, 333 com 60 minutos, 22 digitados e zero com valor zero. Em 13/12, 169 colabs no censo da sombra. Dias e minutos de folha [nao medido]. A intenção histórica de quem deixou o campo vazio é [nao verificado]. `app/docs/BACKLOG.md:1685`, `app/docs/RELATO.md:8569`
- **Sonda mínima.** Ler vínculos e jornadas efetivas dos tipos alcançados por competência e as rubricas diárias correspondentes. Isso mede exposição ao cadastro, preservando a limitação sobre a intenção histórica. `app/escala/alimentacao.py:240`, `app/ponto/services/dia_pago.py:994`
- **(3-5) Saída.** Aviso já entregue. Zero voltas. Dependência de juiz em unificação [nao verificado]. Testes existentes pela porta de cadastro. `app/docs/RELATO.md:8579`, `app/escala/tests/test_o235_ajuda_do_intervalo.py:29`, `:45`, `:57`

## 7. ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA

- **(0) Viva, registrada.** `app/docs/BACKLOG.md:1385`
- **(1) Defeito estrutural permanece.** `EmpresaAdmin` permite editar os campos de HE. O escritor `atualizar_empresa` existe e é usado pelos comandos de produção. A tela ordinária de Empresa não oferece esses oito campos. `app/colaboradores/admin.py:7-20`, `app/colaboradores/services/estrutura.py:18-22`, `app/colaboradores/views.py:625-628`, `app/ponto/management/commands/aplicar_janela_he_total.py:119-125`
- **(2) Medida.** Em 10/10, 15 campos expostos, oito de HE. Alterações efetivamente feitas pela porta paralela, colabs, dias e minutos por competência [nao medido]. `app/docs/BACKLOG.md:1385`
- **Sonda mínima.** Censo do formulário efetivo `EmpresaAdmin.get_form`, histórico das alterações do admin e `LogAuditoria`. Onde houver antes/depois, confrontar o efeito das configurações na apuração real por competência e no TXT. `app/core/models.py:285-306`, `app/core/configuracao_efeito.py:219-237`, `app/ponto/services/fechamento.py:654-686`
- **(3-4) Saída.** Cabe na porta de cadastro e no escritor existente. A L-007 decide a unicidade do escritor. **Lei falta** para estender a restrição a toda a entidade, incluindo inclusão e exclusão. As candidatas L-004 e L-007 estabelecem escopo e escritor, enquanto `SoLeitura` abrange todos esses atos. `app/docs/LEIS.md:62`, `:65`, `app/core/admin.py:53-75`, `app/docs/BACKLOG.md:1385`. Alteração da classificação estrutural precisa ser coordenada com a PIRAMIDE. `app/docs/BACKLOG.md:2421`
- **(5) Apetite.** Uma volta de censo e uma de proteção dos oito campos pela porta, propostas. `app/colaboradores/admin.py` e teste. A restrição geral espera `!` pelo escopo de negócio registrado. A proteção da porta dispensa alterar motor ou dados de escala e vínculo. `CLAUDE.md:193-196`

## 8. LOTE-ATRASO-ADMITIDO

- **(0) Viva, estacionada em `!`.** A tela antecedente foi fechada em 09/10. A ordem do lote continua registrada para depois da S5b. `app/docs/BACKLOG.md:1475-1476`
- **(1) O sistema tem validação individual.** O lote atual limita-se à classe A. `classe_do_lote` manda para B a resposta fora do envelope folhista. `app/chamados/services/validacao.py:708`, `:1196-1280`, `:1361-1403`
- **(2) Medida.** Em 01/10, 757 respostas examinadas, incluindo 153 atrasos, 178 antecipações e 426 fora do marco. Elegíveis pelo futuro teto, pessoas, dias e minutos efetivamente descontados [nao medido]. `app/chamados/juizes.py:2175-2178`
- **Sonda mínima.** Consumir `fila_validar_classificada`, `delta_da_resposta` e `folha_julga_pontualidade`, identificando atrasos admitidos pelo sinal e pelo tipo de marco. Agrupar por competência e medir DIFF das rubricas em memória, sem chamar o escritor. `app/chamados/services/validacao.py:1442-1468`, `app/chamados/juizes.py:2138-2243`
- **(3-4) Saída.** A validação individual já oferece saída ao admin. O lote depende das entradas de marco e dia usadas pela RESOLVER-F1 e DIA-DA-BATIDA. **Lei falta** para o valor do teto cadastral e as condições da ampliação. L-084, L-093 e o envelope atual não concedem esse lote adicional. `app/docs/LEIS.md:118`, `:113`, `app/docs/PROMPTS.md:314-316`, `app/chamados/services/validacao.py:1387-1401`
- **(5) Apetite.** Zero voltas agora. Duas propostas após censo e `!`, usando cadastro, validação existente, view, template e testes. O ato que move dinheiro permanece sujeito à autorização literal. `app/docs/BACKLOG.md:1476`, `CLAUDE.md:193-196`

## 9. O10 — TROCA-DE-PLANTÃO

- **(0) Absorvida.** A construção seguiu como O10-TROCA-DE-PLANTAO-ENTRA. A porta documental da permuta recíproca pousou em 17/12, com saldo de tela. `app/docs/BACKLOG.md:2825`, `:2829`, `:2877`
- **(1) Parcial.** `trocar_plantao` já valida o par, os documentos e escreve as células com trilha e recálculo. A oferta atual de Resolver dia ainda não oferece a troca simples pelo caminho examinado. `app/ponto/portas/celula.py:895-981`, `app/colaboradores/services/calendario.py:96-139`
- **(2) Medida.** O censo de 01/10 corrigiu o anterior para 16 lançamentos, 12 aprovados, dois rejeitados e dois aguardando. Colabs, dias e minutos efetivos no TXT [nao medido]. `app/docs/BACKLOG.md:1455`
- **Sonda mínima.** Cruzar `Ausencia` do tipo `troca_de_plantao`, trilha do escritor, cedente, substituto e rubricas de falta, HE100, AN e intra no `DiaPago` e TXT vigente. Agrupar pela competência de apuração. `app/ponto/portas/celula.py:895-981`, `app/ponto/services/fechamento.py:1975`, `app/folha/export.py:460-462`, `:804`, `:881`
- **(3-4) Saída.** SOLO vai à lista do admin para obtenção do par. A tela é fatia da O10-TROCA-DE-PLANTAO-ENTRA e cruza RESOLVER-F1 e FOLGA-TRABALHADA-RESOLVE no botão, ORDEM-CADASTRO-CELULA na escrita e O121 nas guardas de competência. `app/docs/PROMPTS.md:1898-1907`, `app/docs/BACKLOG.md:1165`, `:1414`, `:2232`, `:2586`
- **(5) Apetite.** Uma volta de sonda/lista. A UI fica na dona. Arquivos de calendário, Resolver e escritor de células. A conversão dos legados exige DRY e `!` quando toca escala ou gravado exportado. `app/docs/CORTES.md:465`, `CLAUDE.md:193-196`

## 10. O95 — PAUSA DECLARADA ABSORVE QUEM NÃO VOLTOU

- **(0) Baixada.** Baixa de 07/12 e destinação à lista do DP em 11/12. `app/docs/BACKLOG.md:1583`
- **(1) Existe resgate.** A absorção pelo marco continua, mas `_fechar_aberto_na_pausa_sem_volta` recupera a saída quando há fato posterior que permite fechar o turno. A cobertura de todos os casos residuais é [nao verificado]. `app/ponto/turnos.py:1091-1175`, `:1363-1383`, `:1505-1510`
- **(2) Medida.** Em 27/09, col727 com perda de 38,02 h em sete dias. A candidata medida recuperava de 135,47 para 159,49 h, mas produzia efeitos em outros colabs. Em 15/11, desligar o resgate na sombra afetou 66 colabs da emp2, com redução de 44,75 h trabalhadas. Passivo atual [nao medido]. `app/docs/BACKLOG.md:1583`, `app/docs/RELATO-ARQUIVO.md:45639`
- **Sonda mínima.** Executar `turnos_do_colab` e `realizado_dos_turnos`, contar saídas absorvidas sem retorno, identificar quais o resgate corrigiu e comparar o restante com as rubricas pagas, por competência. `app/ponto/turnos.py:690`, `:1864`, `app/ponto/services/dia_pago.py:917`
- **(3-4) Saída.** Lista ao DP para resíduos de BATIDA. Caso estrutural pela regra vai à V3 e à dona DIA-DA-BATIDA, que absorveu MOTOR-LE-O-TURNO. `app/docs/BACKLOG.md:2574`, `app/docs/LEIS.md:124`, `app/docs/CORTES.md:1506-1509`
- **(5) Apetite.** Zero voltas de construção independente. Uma sonda. Eventual nova cura no pareamento pertence à dona, com `!` se alcançar o motor ou o gravado exportado. `CLAUDE.md:193-196`, `:273-281`

## 11. O68 — APOSENTAR O PLANO B NO DINHEIRO

- **(0) Viva como saldo.** O registro permanece aberto e o caminho alternativo continua declarado no código. `app/docs/BACKLOG.md:1566`, `app/docs/RELATO.md:15367`
- **(1) Parcial.** O motor já alimenta o pareamento com papéis vindos das células e da ata. Sem essa resposta, ainda existe recurso ao tipo gravado. `app/ponto/motor_calculo_v2.py:509-564`, `:674-732`, `app/ponto/turnos.py:1387-1389`
- **(2) Medida.** Em 26/09, 758 dias-colab em 199 colabs, 614 órfãos na ata. Em 27/09, classe B de 27 colabs e 733,7 h. Saldo atual e minutos de erro efetivamente exportados [nao medido]. `app/docs/BACKLOG.md:1566`, `:1593`
- **Sonda mínima.** Instrumentar em memória as decisões do pareador e do motor para distinguir ata explicada, órfã e fallback. Medir rubricas por competência, colabs e dias, incluindo o universo que deixaria de ser exportável. `app/ponto/services/fechamento.py:167`, `:2271-2280`, `app/folha/export.py:881`
- **(3-4) Saída.** FATIA DE DIA-DA-BATIDA-JUIZ-UNICO, com censo da PIRAMIDE e casos da V3. Os resíduos de BATIDA encaminham-se à lista única do DP. A parte de aposentadoria de relatórios requer censo próprio de rotas. `app/docs/BACKLOG.md:1566`, `:2574`, `app/docs/CORTES.md:1502-1512`
- **(5) Apetite.** Uma sonda e, se autorizada, uma fatia da dona com teto próprio. Toca `motor_calculo_v2.py`, `turnos.py`, `juiz_batida.py` e leitores de exportação. O aval de critério da parte (a) possui condições expressas. A parte (b) exige parada com a tabela e `!`. `app/docs/BACKLOG.md:1566`, `app/docs/LEIS.md:111`, `CLAUDE.md:193-196`

## 12. INTERVALO-DECLARADO

- **(0) Viva no registro.** A ENTRADA de 11/12 ainda a classificava como obra pelo alcance então conhecido. `app/docs/BACKLOG.md:1716`, `app/docs/RELATO.md:6842`
- **(1) O fluxo principal já existe.** O cartório emite furo parcial a partir das lâmpadas. A emissão complementa os marcos faltantes com dedup, e a validação materializa e recalcula. O vigia antigo de intervalo ausente foi aposentado como emissor. Falta comprovar a cobertura específica de saída ausente com retorno registrado e a redação integral solicitada no corte. `app/ponto/services/cartorio.py:2158-2196`, `:2287-2353`, `app/chamados/services/disputa_emissao.py:921-989`, `:1320-1343`, `app/chamados/services/validacao.py:850-870`, `app/ponto/management/commands/detectar_intervalo_ausente.py:98-164`
- **(2) Medida.** Em 23/10, competência 10, 132 dias, 84 colabs e 7.884 minutos de intra indenizada. Em 18/11, havia 152 dias com intra indenizada entre 636 dias ímpares da comp 11. Quantos tinham a causa específica e quantos minutos foram indevidamente pagos [nao medido]. `app/docs/BACKLOG.md:1716`
- **Sonda mínima.** Consumir `furos_intervalo` e `estado_da_lampada`, selecionando retorno aceso e saída apagada no DNA. Excluir pausa livre, confrontar a identidade do fato com perguntas vivas, validadas e materializadas. Ler a intra devida pela apuração em memória e a gravada via `rubricas_do_dia`. Agrupar por competência, colab, dia e minutos. `app/ponto/management/commands/detectar_intervalo_ausente.py:29-89`, `app/chamados/services/disputa_emissao.py:921-989`, `app/ponto/services/fechamento.py:167`, `app/ponto/servi

[truncado em 20000 de 22808 caracteres]

## 23/12 16:22 · sessao 25d49315edc2 · - · - · origem=Ronald (tmux)

- A prévia da tela de exportação lê **o mensal gravado**, via `dias_que_seguram` e `classificar_export` sem lista injetada. O botão aparece quando há elegíveis. `app/templates/folha/exportar.html:30`, `app/folha/views.py:339-473`, `app/folha/fora_da_folha.py:151`, `app/folha/export.py:903-908`.
- O POST efetivo usa **a apuração atual**, via `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True)`, passando os objetos retornados ao classificador e montador. Quem permanece fora do universo não entra no TXT. `app/folha/urls.py:21`, `app/folha/views.py:203-210,260`, `app/ponto/services/fechamento.py:758-762`.
- As guardas anteriores verificam carimbo verde, integração e existência de algum fechamento aberto/aprovado da empresa. As posteriores verificam linhas e layout. O arquivo é registrado com hash, conteúdo e trilha. `app/folha/views.py:127-319`, `app/folha/models.py:174-187`. A guarda de leitura do gravado contempla somente 09/2026. `app/ponto/services/fechamento.py:39-54,801-818`.
- A pauta pago × devido, para empresas entregues, classifica ausência de cálculo como `sem_devido`, imprime o ID e pula a escrita de pauta. A escrita se restringe a `com_diferenca`, em comando avulso. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:96-142,163-218`, `app/config/crons.py:916-921`.
- Na sonda, `classificar_export(..., fechamentos=lista, abertos_gravados=mapa)` retorna itens com ID, status e motivo. `montar_linhas_export(..., itens=itens, fechamentos=lista)` retorna `(linhas, entra_set)`. Elegibilidade e emissão efetiva podem divergir quando não há eventos emitíveis. Eventos horários vêm de `eventos_do_fechamento_da_competencia`. Faltas no TXT são dias decididos, enquanto o mensal guarda `horas_falta`. `app/folha/export.py:388-475,825-859,956-969,1156-1163,184-185,215-221`, `app/ponto/models.py:432`.

## 23/12 16:22 · sessao 651b3c0951ae · - · - · origem=Ronald (tmux)

**4. Regra:** para desligamento anterior à janela, o corte manda aposentar a linha gravada (`app/docs/CORTES.md:548`). Para outras causas de exclusão, **lei falta** [nao verificado]. Candidatas lidas: L-113 (`app/docs/LEIS.md:160-161`), contrato O121 (`app/docs/CORTES.md:996-1005`), regra de regravação (`app/docs/CORTES.md:1293-1301`), O50 (`app/docs/CORTES.md:939-945`).

**5. Saídas existentes:**

- O comando manual `pauta_pago_x_devido_exportada` examina lista fechada de pessoas em competência entregue. Ausência de apuração resulta em `sem_devido`, com motivo impresso. Somente `com_diferenca` produz pauta (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:67-96,111-141,163-172`). Portanto, não representa guarda anterior à exportação.
- A tela de fechamento e seus lotes filtram gravados pelo universo da competência, omitindo x_1 (`app/ponto/views.py:1104-1110,1140-1165`).
- O vigia de projeções vencidas pode identificar o resíduo quando `derivado_em` é nulo. Lista até 40 IDs (`app/ponto/services/fechamento.py:2188-2241`, `app/ponto/management/commands/projecoes_vencidas.py:39-68`). Presença dos IDs do anexo nessa lista [nao verificado].
- A lista DP de homologação da 11 e a lista da O50 são ações específicas (`app/docs/CORTES.md:1014,1298,1386`). Cobertura de x_1 e execução anterior ao TXT [nao verificado].

_6887 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
