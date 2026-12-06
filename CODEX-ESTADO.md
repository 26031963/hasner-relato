# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 14:44** · publicado em **06/12/2026 14:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 14:44 · sessao 9c35e0904256 · CERCA-DO-DEV-0612 · leitura · origem=Code

RESUMO: verde | proximo: medir as duas janelas a partir de 07/12 14:33 | onde: app/docs/BACKLOG.md:2341  
leis lidas: LEI-AKITA 2, 4, 8 e 9 (CLAUDE.md:14, CLAUDE.md:19, CLAUDE.md:29, CLAUDE.md:31), L-003 (app/docs/LEIS.md:61), CERCA-DO-DEV-0612-1435 (app/docs/PROMPTS.md:3584).

`padrao=n/a (medida)`. O medidor passou pela comparação dos três trechos extraídos com o fonte e por casos sintéticos de borda, p95 e recusa. Os agregados reais estão pendentes. O lado depois fecha em 07/12 às 14:33. A promoção deste texto para `r.md` pelo wrapper está [nao verificado]. `bin/codex_pergunta.sh:727`, `bin/codex_pergunta.sh:728`, `bin/codex_pergunta.sh:732`, `bin/codex_pergunta.sh:1087`, `bin/codex_pergunta.sh:1098`, `app/docs/BACKLOG.md:2341`.

- **Série.** O comentário `#V:health_serie` aparece também na recusa por falta de série. Para conferir, abra `hser=` e compare os dois textos entre aspas simples com as capturas de `re_serie`. São o valor integral de `u` e o programa `awk`, repassados como `awk -v u="$ua_portao" "$awk_serie"`. O filtro de janela entrega a linha inteira ao programa original. Em `hlim=`, confira o mesmo `sort -g` e o `awk` extraído que seleciona o posto `ceil(0,95 × n)`. O p95 é em segundos e sai como `NA` se a série filtrada estiver vazia. `bin/codex_pergunta.sh:724`, `bin/codex_pergunta.sh:727`, `bin/codex_pergunta.sh:728`, `bin/codex_pergunta.sh:730`.
- **Recusas.** Conta cada `wrapper.out` uma vez quando o diagnóstico é `health_lento` e o resultado final é `rc=2 motivo=PORTAO`. A hora vem do **mtime do próprio `wrapper.out`**, como aproximação do fim da chamada. A leitura histórica depende de os arquivos disponíveis preservarem esse mtime. `bin/codex_pergunta.sh:189`, `bin/codex_pergunta.sh:475`, `bin/codex_pergunta.sh:547`, `bin/codex_pergunta.sh:711`, `bin/codex_pergunta.sh:732`, `app/docs/MODO-CHAT-CODEX.md:27`, `app/docs/MODO-CHAT-CODEX.md:31`.
- **Janela.** `INI` entra e `FIM` fica de fora, com corte em `14:33:00` no fuso `America/Sao_Paulo`. O carimbo do access log vem sem offset. O script assume o mesmo fuso para o carimbo e aceita `TZ_ACCESS_CORE` se o logger usar outro. O fuso efetivo do logger está [nao verificado]. `app/gunicorn.core.conf.py:75`, `app/gunicorn.core.conf.py:76`, `app/docs/INFRA.md:14`.

`mede_cerca.sh INI FIM`

```bash
#!/usr/bin/env bash
set -uo pipefail

falha() { printf '%s\n' "$1" >&2; exit 1; }

extrai_awk() {
  # bin/codex_pergunta.sh:712,727,728
  local linha dentro=0 series=0 postos=0 literal="'([^']+)'"
  local re_serie='^[[:space:]]*hser="\$\(awk -v u='"$literal $literal"
  re_serie+=' "\$VIVO"/app/logs/access-core\.log\* 2>/dev/null\)"[[:space:]]+#V:health_serie[[:space:]]*$'
  local re_p95='^[[:space:]]*hlim="\$\(printf '"$literal"' "\$hser" \| sort -g \| awk '"$literal"'\)"[[:space:]]*$'
  while IFS= read -r linha; do
    [[ $linha == '  _portao() {' ]] && dentro=1
    (( dentro )) || continue
    [[ $linha == '  }' ]] && break
    if [[ $linha =~ $re_serie ]]; then
      ua_portao=${BASH_REMATCH[1]}
      awk_serie=${BASH_REMATCH[2]}
      ((series+=1))
    elif [[ $linha =~ $re_p95 ]]; then
      [[ ${BASH_REMATCH[1]} == '%s\n' ]] || return 1
      awk_p95=${BASH_REMATCH[2]}
      ((postos+=1))
    fi
  done
  (( series == 1 && postos == 1 ))
}

serie_na_janela() {
  # app/gunicorn.core.conf.py:75,76; bin/codex_pergunta.sh:727
  LC_ALL=C awk -v ini="$ini_log" -v fim="$fim_log" '
    {
      t = substr($0, 1, 19)
      if (substr($0, 20, 1) == " " && t >= ini && t < fim) print $0
    }
  ' "$@" | awk -v u="$ua_portao" "$awk_serie"
}

classifica_recusa() {
  # bin/codex_pergunta.sh:189,475,547,711,732
  awk '
    /^construtor: vaga [0-9]+ fechada pelo portao \([0-9]+ outra\(s\) viva\(s\)\): \/health\/ do saas_core lento: [0-9]+[.][0-9]+ s > p95 [0-9]+([.][0-9]+)? s da serie do proprio \/health\/ \(rc 2; Codex nao chamado\)$/ {
      lento = 1
    }
    /^CODEX_RESULTADO rc=[0-9]+ motivo=[A-Z_]+$/ {
      conta = (lento && $0 == "CODEX_RESULTADO rc=2 motivo=PORTAO")
      lento = 0
      next
    }
    NF { conta = 0 }
    END { print conta+0 }
  ' "$@"
}

conta_recusas() {
  # app/docs/MODO-CHAT-CODEX.md:27,31
  find -P "$vivo/logs" -type f -name wrapper.out -print0 |
    {
      total=0
      while IFS= read -r -d '' arquivo; do
        hora=$(stat -c %Y -- "$arquivo") || exit 1
        (( hora >= ini_s && hora < fim_s )) || continue
        conta=$(classifica_recusa "$arquivo") || exit 1
        ((total+=conta))
      done
      printf '%s\n' "$total"
    }
}

minuto='^[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}$'
[[ $# == 2 && $1 =~ $minuto && $2 =~ $minuto ]] ||
  falha "uso: mede_cerca.sh 'AAAA-MM-DD HH:MM' 'AAAA-MM-DD HH:MM'"

fuso=America/Sao_Paulo
ini_s=$(TZ="$fuso" date -d "$1" +%s 2>/dev/null) || falha 'INI invalido'
fim_s=$(TZ="$fuso" date -d "$2" +%s 2>/dev/null) || falha 'FIM invalido'
agora_s=$(date +%s) || falha 'relogio indisponivel'
(( ini_s < fim_s && fim_s <= agora_s )) || falha 'janela invalida ou ainda aberta'

fuso_log=${TZ_ACCESS_CORE:-$fuso}
ini_log=$(TZ="$fuso_log" date -d "@$ini_s" '+%F %T') || falha 'INI do log invalido'
fim_log=$(TZ="$fuso_log" date -d "@$fim_s" '+%F %T') || falha 'FIM do log invalido'

extrai_awk 2>/dev/null < bin/codex_pergunta.sh ||
  falha 'forma de hser ou hlim inesperada em _portao'
vivo=$(cd -- "${CODEX_VIVO:-.}" 2>/dev/null && pwd -P) ||
  falha 'raiz dos logs inacessivel'
shopt -s nullglob
acessos=("$vivo"/app/logs/access-core.log*)
(( ${#acessos[@]} )) || falha 'serie de acesso indisponivel'

serie=$(serie_na_janela "${acessos[@]}" 2>/dev/null) ||
  falha 'falha ao ler a serie'
n=$(printf '%s\n' "$serie" | awk 'NF {n++} END {print n+0}') ||
  falha 'falha ao contar amostras'
# bin/codex_pergunta.sh:728. -T /dev/null impede temporarios do sort.
p95=$({ printf '%s\n' "$serie" | sort -g -T /dev/null | awk "$awk_p95"; } 2>/dev/null) ||
  falha 'falha ao calcular p95'
recusas=$(conta_recusas 2>/dev/null) || falha 'falha ao ler wrapper.out'

printf 'n=%s p95_s=%s recusas_health_lento=%s\n' "$n" "${p95:-NA}" "$recusas"
```

A partir da raiz que contém o wrapper, execute o bloco direto do `r.md`. A primeira saída é **antes** e a segunda é **depois**. Use `CODEX_VIVO` se os dois diretórios de logs estiverem em outra raiz. `bin/codex_pergunta.sh:110`, `bin/codex_pergunta.sh:727`, `app/docs/MODO-CHAT-CODEX.md:27`, `app/docs/BACKLOG.md:2341`.

```sh
relatorio=/caminho/para/r.md
mede_cerca() {
  sed -n '/^```bash$/,/^```$/{ /^```/d; p; }' "$relatorio" |
    bash -s -- "$@"
}
mede_cerca '2026-12-05 14:33' '2026-12-06 14:33'
mede_cerca '2026-12-06 14:33' '2026-12-07 14:33'
```

## 06/12 14:44 · sessao 4eed4eab8e20 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: vermelho 16 | proximo: isolar a leitura do marco sem par no juiz existente | onde: app/chamados/juizes.py:1051  
leis lidas: LEI-AKITA origem e testemunha (`CLAUDE.md:11`, `CLAUDE.md:14`), L-061 (`app/docs/LEIS.md:95`), L-085/L-088/L-089 (`app/docs/LEIS.md:117`, `app/docs/LEIS.md:120`, `app/docs/LEIS.md:121`), L-092/L-113/L-117/L-124/L-130 (`app/docs/LEIS.md:125`, `app/docs/LEIS.md:155`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:145`, `app/docs/LEIS.md:151`), RESPOSTA-LEI-A-TELA-2411-0050 (`app/docs/CORTES.md:649`), ATELA-L088-0612-1310 (`app/docs/PROMPTS.md:3578`).

Conteúdo de `r.md` entregue aqui, em modo só leitura. O RELATO identifica `659cd8703` como base e `e5754a513` como commit da ATELA. Os pais e os diffs de `5bcc9c666` estão [nao verificado]. O anexo traz os nomes dos vermelhos. As exceções abaixo foram reproduzidas em memória na cópia. `app/docs/RELATO.md:412`, `app/docs/RELATO.md:415`.

### 1. Dez ERROR — (a), import da ATELA no caminho comum do C6

`fato_do_marco_no_espelho` importa `marco_sem_par_do_chamado` antes de saber se a pergunta cobra sem par. O dublê compartilhado do C6 só expõe `marcos_pendentes`. Os dez métodos reproduziram o mesmo `ImportError`. Alimentação chega pela vitalidade da pergunta. Sentinela chega pela materialização sem slot. O lado anterior é SENTINELA-DO-SLOT volta 5, cura `e6cb7d127` e separação do harness em `f1d73910b`. O lado novo é a leitura especial da ATELA, `e5754a513`. `app/chamados/juizes.py:1051`, `app/chamados/juizes.py:1622`, `app/chamados/juizes.py:849`, `app/chamados/tests/e3_c8b_apoio.py:170`, `app/docs/RELATO.md:3824`, `app/docs/RELATO.md:3827`, `app/docs/RELATO.md:415`.

| Vermelho | Prova no teste | [nao verificado]
|---|---|
| `test_slot_hora_noturno_alimenta_grade_vinculo_e_plantio_reais` | `app/chamados/tests/test_e3_c8b_sem_banco.py:437` |
| `test_RED_sentinela_volta5_plantio_sem_ts_de_resposta_vigente` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:270` |
| `test_sem_slot_25844_batida_depois_do_corte_nao_prova_a_luz` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:106` |
| `test_sem_slot_25844_duas_pausas_exigem_as_duas_voltas` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:117` |
| `test_sem_slot_25844_luz_do_dia_nao_prova_vinculada_de_outro_dia` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:83` |
| `test_sem_slot_25844_tipo_da_vinculada_diverge_do_marco` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:125` |
| `test_sem_slot_25844_tipo_real_da_luz_diverge_do_marco` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:133` |
| `test_sem_slot_25844_vinculo_prova_a_luz_com_resposta_divergente` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:171` |
| `test_sem_slot_27212_vinculo_em_outro_marco_deixa_saida_sem_lastro` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:183` |
| `test_sem_slot_vinculo_precisa_do_tipo_do_marco_cobrado` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:143` |

**Cura mínima na origem.** Mover o leitor puro `marco_sem_par_do_chamado` para `ponto/marcos.py` e importar `marcos_acesos` dentro do ramo que reconheceu o marco especial. O ensaio dessa mudança em memória passou os dez métodos acima. `app/ponto/services/lastro.py:62`, `app/ponto/marcos.py:1`, `app/chamados/juizes.py:1051`.

### 2. Dois FAIL — a ata em curso é publicada depois do primeiro consumidor [nao verificado]

O ramo normal monta a ata, chama o supra e só depois publica o mesmo objeto em `_tl.atas`. Na primeira chamada, o supra recebe a ata pelo argumento, enquanto `ata_deste_julgamento` ainda lê a entrada anterior ou `None`. A inversão é visível na cópia. A asserção registrada no traceback da inteira está [nao verificado]. `app/ponto/services/cartorio.py:78`, `app/ponto/services/cartorio.py:1530`, `app/ponto/services/cartorio.py:1568`, `app/ponto/services/cartorio.py:1603`.

- **(a) — `test_MORDE_ramo_normal_entrega_a_ata_deste_julgamento`.** F1C4-3-EMISSORES, pouso `836c57b7`, exige identidade entre a ata entregue ao supra e a ata em curso. A etapa de sem par da ATELA ficou entre a consulta e a publicação. `app/ponto/tests/test_f1c4_3_supra_pergunta_ao_juiz.py:134`, `app/docs/RELATO.md:16524`, `app/ponto/services/cartorio.py:1582`, `app/ponto/services/cartorio.py:1603`.
- **(b) no contrato — `test_v2_primeira_ata_antes_do_consumidor_e_duas_relavras`.** RAZAO-DA-SOBRA, pouso `c45e9d33a`, exige que o primeiro supra já veja a ata em curso com as razões e que duas relavras preservem o resultado. A mesma inversão quebra a primeira comparação. Se a regressão entrou no commit da ATELA ou na composição do merge está [nao verificado]. `app/ponto/tests/test_razao_sobra_lavra.py:45`, `app/ponto/tests/test_razao_sobra_lavra.py:58`, `app/ponto/tests/test_razao_sobra_lavra.py:63`, `app/docs/RELATO.md:575`, `app/ponto/services/cartorio.py:1568`, `app/ponto/services/cartorio.py:1603`.

**Cura mínima na origem.** Publicar `_ata_agora.ata` imediatamente após montá-la, antes de `classificar_dia`. Acrescentar `batida_sem_par` ao mesmo objeto após o protesto e conservar a ordem de carimbar antes de emitir ou repassar. `app/ponto/services/cartorio.py:1530`, `app/ponto/services/cartorio.py:1590`, `app/ponto/services/cartorio.py:2035`, `app/ponto/services/cartorio.py:2040`.

### 3. Um ERROR e dois FAIL — (b) no contrato da lavra final

- **`test_cartorio_lavra_ids_dos_chamados_que_protestaram`.** O teste do OS6 executa isoladamente o último bloco AST do laço e exige os PKs ordenados na ata enviada ao carimbo. O bloco agora começa lendo `_ata_agora`, montada antes do recorte. Reproduzi `NameError` nessa linha. O contrato dos acusadores é do OS6, com alteração registrada em `73a60ef96` e pouso `dc4b9867d`. A ordenação continua presente no caminho completo. `app/ponto/tests/test_os6_lastro_sem_banco.py:23`, `app/ponto/tests/test_os6_lastro_sem_banco.py:37`, `app/ponto/services/cartorio.py:2003`, `app/ponto/services/cartorio.py:2006`, `app/docs/RELATO.md:1053`, `app/docs/RELATO.md:21190`.
- **`test_MORDE_o_cartorio_dispensa_nos_tres_lugares_em_que_monta_a_ata`** e **`test_MORDE_os_tres_lugares_passam_o_dia`.** Ambos reproduziram `2 != 3`. As duas chamadas atuais passam `dia`. O terceiro ponto do contrato de AUSENCIA-ATA-DISPENSA / ATA-NAO-DISPENSA-JUSTIFICADA, `44e268a8`, era a montagem na lavra final. A cópia congelada da E4B mostra essa montagem. A cópia atual reaproveita a ata já dispensada no ramo normal. `app/ponto/tests/test_ausencia_ata_dispensa.py:47`, `app/ponto/tests/test_ausencia_ata_dispensa.py:79`, `app/ponto/services/cartorio.py:1327`, `app/ponto/services/cartorio.py:1531`, `app/ponto/services/cartorio.py:2003`, `app/chamados/tests/e4b_c12_base.json:24`, `app/docs/RELATO.md:11815`.

**Cura na origem.** Recompor o trecho final de `_julgar_colab_corpo` a partir do bloco de lavra do pai do main, preservando a dispensa com o `dia` da grade, os acusadores e a sequência `carimbar → emitir/repassar`. A ATELA depende dessa sequência para o C6 ler a célula gravada. O commit que suprimiu a terceira chamada e o encaixe mínimo que satisfaz os três selos com uma só ata estão [nao verificado]. O RELATO registra os mesmos dois selos de contagem vermelhos na raia BECO `c6d75ede8`, o que impede atribuir a supressão exclusivamente à ATELA pela lista do anexo. `app/ponto/services/cartorio.py:2002`, `app/ponto/services/cartorio.py:2029`, `app/ponto/services/cartorio.py:2039`, `app/docs/RELATO.md:677`, `app/docs/RELATO.md:681`.

### 4. Um FAIL — (c) provável, smoke Chromium

**`test_salvar_atestado_como_falta_atualiza_efeito_chips_e_painel`.** O teste verifica primeiro a gravação pelo Django e depois mede a recarga, os chips e o painel no Chromium. O helper usa interceptação assíncrona CDP. O RELATO registra falha intermitente nesse smoke com `Invalid InterceptionId.` e aponta a obra SMOKE-CHROMIUM-ENCERRA-0. A asserção que caiu nesta inteira e a repetição da mesma assinatura estão [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:165`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:175`, `app/core/tests/smoke_feriado_chromium.js:62`, `app/core/tests/smoke_feriado_chromium.js:93`, `app/docs/RELATO.md:683`, `app/docs/RELATO.md:686`.

## 06/12 14:42 · sessao 0cafc3e524a0 · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: conferir a atribuição por rubrica da comp 10 no delta_c4 já gerado | onde: app/docs/RELATO.md:436,450–451  
leis lidas: L-085, L-092, L-097, L-099 e L-113 (app/docs/LEIS.md:115,117,122,125,155–156), DINHEIRO 1–2 (.claude/skills/dinheiro-e-exportacao/SKILL.md:20–39), GUARDA-10-B e GUARDA-10-LISTA-DP (app/docs/PROMPTS.md:2967,2970), RAMO2-LEI-A, CINCO item 1 e HERANCA-PELO-CINCO (app/docs/PROMPTS.md:3401,3462,3579).

### 1. Comp 10/2026 — DIFF do anexo raspado

**Zero comprovado no recorte para `horas_extras_100_feriado`: 0 linhas, 0 PKs, 0 h nas empresas 2, 3 e 4.** O mesmo vale para `horas_extras` e `horas_extras_100`. Conferi os dois lados dos blocos nas linhas 1–371, inclusive `372c522,527`, e as duas entradas da comp 10 para o PK 857 no bloco `930,1118c1247,1263`, posições 1247–1248 do lado `>`. O zero se refere à mudança entre os motores no recorte. As divergências de HE100-feriado de 15 PKs registradas no RELATO vieram da comparação entre o gravado e o motor atual. (delta_c4/delta.txt:1–372, delta_c4/script.py:57–75, app/docs/RELATO.md:463)

A tabela conta as linhas `<` e `>` do DIFF e os PKs distintos por rubrica. A soma é a variação de `hoje − gravado` do lado `>` menos a do lado `<`, no recorte. A única chave da comp 10 com os dois lados é empresa 2, PK 673, `inconsistencias`: o motor antes dava 2, o depois dá 0 e o gravado é 1. A contribuição dessa chave é **−2**. Somando somente as linhas `>` dessa rubrica na empresa 2, o resultado é **−181**. (delta_c4/delta.txt:178–186, delta_c4/script.py:57–75)

| Empresa | Rubrica | Linhas | PKs distintos | Soma | Fonte |
|---|---|---:|---:|---:|---|
| 2 | `horas_trabalhadas` | 98 | 98 | +67,34 h | delta_c4/delta.txt:2–280 |
| 2 | `inconsistencias` | 107 | 106 | −182 | delta_c4/delta.txt:3–279 |
| 2 | `horas_noturnas` | 9 | 9 | +6,76 h | delta_c4/delta.txt:59–236 |
| 2 | `turnos_abertos` | 17 | 17 | −34 | delta_c4/delta.txt:16–277 |
| 2 | `horas_extras_100_noturna` | 2 | 2 | +2,07 h | delta_c4/delta.txt:13,221 |
| 2 | `horas_reflexo_dsr` | 1 | 1 | −0,1838 h | delta_c4/delta.txt:60 |
| 2 | `horas_atraso` | 1 | 1 | +0,96 h | delta_c4/delta.txt:169 |
| 3 | `horas_trabalhadas` | 31 | 31 | +51,31 h | delta_c4/delta.txt:282–354 |
| 3 | `inconsistencias` | 29 | 29 | −52 | delta_c4/delta.txt:284–359 |
| 3 | `horas_noturnas` | 3 | 3 | +35,48 h | delta_c4/delta.txt:293,317,328 |
| 3 | `turnos_abertos` | 10 | 10 | −14 | delta_c4/delta.txt:295–355 |
| 4 | `horas_trabalhadas` | 6 | 6 | +3,87 h | delta_c4/delta.txt:360–372 |
| 4 | `inconsistencias` | 7 | 7 | −13 | delta_c4/delta.txt:360–372 |

- Empresa 2: **235 linhas, 155 PKs distintos**. Na HE100 noturna, PKs **200 e 865**. No reflexo DSR, PK **297**. No atraso, PK **634**. (delta_c4/delta.txt:1–280)
- Empresa 3: **73 linhas, 45 PKs distintos**. Em horas noturnas, PKs **81, 129 e 155**. (delta_c4/delta.txt:281–359)
- Empresa 4: **13 linhas, 7 PKs distintos**. Em horas trabalhadas, PKs **28, 29, 33, 37, 44 e 857**. Em inconsistências, os mesmos PKs mais o **27**. (delta_c4/delta.txt:360–372)

**DIFF próprio da obra na comp 10, considerando todas as rubricas: [nao verificado].** O anexo atribui o reflexo DSR do PK 297 a RAMO2-ESTRUTURA. O RELATO registra que o `delta_c4` mistura donos, e o código mostra que o bloqueio pode alterar também minutos trabalhados e noturnos. A ausência de HE100-feriado no recorte comprova o zero dessa rubrica. A atribuição das demais linhas ainda é necessária para registrar o zero da obra inteira. (r.md:17, app/docs/RELATO.md:436,450–451, app/ponto/motor_calculo_v2.py:1655–1663)

### 2. Exportação e aviso ao DP

**A comp 10 consta como paga à mão, sem TXT.** A `GUARDA_COMPETENCIA` tem apenas 09/2026, e a GUARDA-10-B registra a retirada da 10. Todas as linhas da 10 no recorte têm `exportada=0`, obtido pelo juiz `competencia_entregue`, que verifica a existência de TXT vigente por empresa e competência. O estado atual em produção está [nao verificado]. (app/ponto/services/fechamento.py:38–52, app/docs/PROMPTS.md:2967, delta_c4/delta.txt:1–372, delta_c4/script.py:34–39, app/folha/export.py:661–672,693–699)

**O aviso de exportada do DINHEIRO 2/L-092 não se aplica à comp 10.** Se a atribuição demonstrar impacto próprio, cabe a lista da GUARDA-10-B pela L-113. Os dois números a conciliar são **pago à mão** e **devido recalculado**, por PK e rubrica. O pago à mão está fora do sistema e seu valor está [nao verificado]. O formato aprovado para a lista usa o devido **antes e depois do recálculo**. O campo `gravado` do anexo vem do `FechamentoMensal` e não comprova pagamento. Com a atribuição pendente, o recorte não sustenta um aviso próprio desta obra. (app/docs/LEIS.md:125,155–156, .claude/skills/dinheiro-e-exportacao/SKILL.md:25–36, app/docs/PROMPTS.md:2967,2970, delta_c4/script.py:41–47,57–75, app/docs/RELATO.md:436,3355)

### 3. Comp 11/2026 — empresa 2, PK 174

**Confirmado no RELATO: HE100-feriado −62,675 min**, com D em 14/11, D+1 em 15/11 e `d_folga=0`. No DIFF textual, sai a linha `<` com `gravado=6.67` e `hoje=7.72`. Os valores exibidos em centésimos de hora dão uma redução aproximada de **63 min** de 7,72 h para 6,67 h. A precisão de **−62,675 min** vem do registro do `caso_c5`. (delta_c4/delta.txt:372–374, app/docs/RELATO.md:430,450)

## 06/12 14:41 · sessao 60f50bfbf520 · TIPO-NA-FONTE · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: abrir o construtor do item 3 após o pouso da E4B | onde: app/docs/BACKLOG.md:1983
leis lidas: L-007, L-020, L-061, L-084, L-085, L-092, L-099, L-110, L-111, L-113, L-117, L-123, L-124, L-125 e L-127 (`app/docs/LEIS.md:65,71,95,116,117,125,122,136,137,155,156,138,144,145,146,148`), LEI-AKITA e célula soberana (`CLAUDE.md:11,14,19,22,26,29,39,126`), INSTANTE-NA-FONTE, TIPO-ITEM3-NAO-LAVRADA, TIPO-ITEM3-LEGADO, TIPO-ITEM3-ORFAS-INSTANTES, TIPO-ITEM3-DESENHO, CORTE-TIPO-SOMA e LEI-SO-QUANDO-NOVA (`app/docs/PROMPTS.md:2184,2201,2207,2227,2577,2929,3028`), cortes da RAZAO-DA-SOBRA (`app/docs/CORTES.md:658,659`).

### 1. Mapa curto

- **Entrega.** O item 3 é o passo 1 da CADEIA. A primeira chave é `orfas`, com `n_orfas` no mesmo contrato. O escritor `gravar_orfas` monta o par. O leitor recebe um tipo fechado, com operação por estado nomeado, sem `bool`, `len`, iteração ou default implícito. O corte ordena escritor → estoque → leitores → tripwire. O pronto exige dois selos por nome com mutante, `acessos_crus_ata` com meta zero e DIFF de frota zero por leitor. A chave paralela `orfas_instantes` saiu pelo corte A. A mudança de representação para instante na fonte pertence ao passo 2. O LASTRO vem no passo 3 e o selo da célula no passo 4. `app/docs/BACKLOG.md:2081,2082` · `app/docs/PROMPTS.md:2227,2577,2929` · `app/docs/RELATO.md:7269`
- **Hoje, em `bb2883088f2dcb20d4b4804b8c28a720aa720964`.** O item 1 pousou. O cartório ainda grava horas `HH:MM` e a contagem diretamente em `ata_do_dia`. A RAZAO-DA-SOBRA já conserva PK, instante com deslocamento e razão por ocorrência em `razoes_orfas`, no horizonte próprio da lavra. `sobras_da_ata` lê essa foto e integra as formas anteriores. O tipo fechado e seu escritor seguem ausentes. `app/docs/RELATO.md:431,5711,590` · `app/docs/BACKLOG.md:2081` · `app/ponto/services/cartorio.py:769,772,799,1497` · `app/escala/orfa_classe.py:105` · `app/escala/services/leitor_celula.py:186,191`
- **Quanto se usa.** A AST contou **20 leituras diretas de produção em 9 arquivos**, 12 de `orfas` e 8 de `n_orfas`, e **3 escritas de chave em 2 funções**. `ata_do_dia` tem três chamadas de produção no próprio cartório. A última medida registrada do estoque, em `71efa33d7` e no schema `juliani`, fechou **158.721 células = 142.485 com o par coerente + 16.236 com ata nula**, com zero nas quatro formas legadas medidas. Estoque e frequência de execução neste hash, e cobertura dos demais schemas, **[nao verificado]**. Em memória, as funções reais confirmaram que duas sobras às `02:00` conservam dois PKs e contagem 2, e que o legado só com contagem 2 projeta `?`, `?`. `app/ponto/services/cartorio.py:1325,1526,1963` · `app/escala/services/leitor_celula.py:191,211` · `app/docs/RELATO.md:3442,3449`

### 2. Censo por AST

Conferi os blobs de **3.663 arquivos Python versionados** do recorte contra o commit. A busca seguiu aliases de import e atribuição, incluindo o alias `_lampadas_do_dia`, e examinou acesso por índice, `.get`, presença da chave e construção do dict. O comando publicado do item 1 retorna **rc 2** neste hash, pois `PARAMS` ainda aponta para `_orfas_da_ata`. Atualizei essa declaração **só em memória** para conferir `sobras_da_ata` e fechei os sítios pela segunda AST. Em `tem_foto_de_sobras`, a segunda leitura identifica as duas chaves iteradas em `any(...)`, no mesmo sítio. O recorte fecha acessos Python diretos ao par. Despacho dinâmico arbitrário e frequência em runtime **[nao verificado]**. `bin/leitores_de_chave.py:18,32,78,748,822` · `app/escala/utils.py:2009` · `app/escala/services/leitor_celula.py:186,191`

**Escritores.** `ata_do_dia` constrói `n_orfas` e `orfas`. `lavrar_veredito` persiste o envelope. A grade também constrói uma ata sintética em `_cj`, com **só a lista**, antes de chamar o pareador. `carimbar_precedencia` pode criar um envelope sem o par e copia o par quando já existe. `app/ponto/services/cartorio.py:757,769,772,1967` · `app/ponto/portas/celula.py:1153,1190,1305` · `app/escala/utils.py:2017,2026,2029`

| Leitor direto de produção | Chave e uso |
|---|---|
| `_celula_furada` | **Ambas**. Presença de sobra depois das guardas da célula e das lâmpadas. `app/chamados/juizes.py:553,565,570` |
| `_plantio_preenche_furo_na_data` | **Lista**. Horas candidatas no eixo da célula dona da pergunta. `app/chamados/services/materializacao.py:453,467,471` |
| `tem_foto_de_sobras`, `sobras_da_ata` | **Ambas**. Presença da foto, lista de horas e complemento legado até a contagem. `app/escala/services/leitor_celula.py:188,205,211` |
| `periodos_do_dia` | **Lista**. Projeta as horas no resultado do juiz da batida. `app/ponto/juiz_batida.py:202,206,209` |
| `medir_sobra_com_tipo_trocado` | **Lista**. Passa as horas à peneira `sobra_na_borda`, que hoje tem `orfas or []`. `app/ponto/management/commands/tripwire_celulas.py:165,264` |
| Cartório | **Contagem** no guarda de `razoes_orfas` e nos insumos sem lâmpadas. **Ambas** no placar de razões e na proteção da foto anterior. `app/ponto/services/cartorio.py:799,889,1160,1504` |
| `_leitura_da_celula` | **Lista**, em dois acessos. Confere se foi medida e depois lê a assinatura de cluster. `app/ponto/services/cluster_espurio.py:29,31` |
| `assinaturas_do_colab` | **Lista**. Conta ocorrências e acumula a distribuição das horas. `app/ponto/services/esmeril_espelho.py:130,135` |
| `vigia_pareador_celula.censo` | **Ambas**. Só extrai as horas quando a contagem é verdadeira. O legado só com lista cai fora desse leitor hoje. `app/ponto/services/vigia_pareador_celula.py:69,74` |

**Leitores pela função existente.** `sobras_da_ata` tem sete chamadas, na própria projeção de grade, no cartório, no supra-juiz e no cartão. Calendário, espelho e fechamento chegam por `sobras_das_linhas`. `insumos_da_ata` também chega ao backfill e ao vigia de ausência. Esses caminhos entram na prova de equivalência. `app/escala/services/leitor_celula.py:219,269,499` · `app/ponto/services/cartorio.py:801,811` · `app/ponto/supra_juiz.py:540` · `app/relatorios/cartao_pela_celula.py:281` · `app/colaboradores/services/calendario.py:458` · `app/ponto/services/espelho.py:508` · `app/ponto/services/fechamento.py:608` · `app/ponto/management/commands/backfill_b5_insumos.py:73` · `app/ponto/management/commands/vigia_b5_ausencia.py:79`

**Acessor tipado.** Zero definições, imports e chamadas no hash. A cópia histórica `12e424d5f` fornece os nomes de controle da busca, entre eles `LeituraOrfas`, `leitura_orfas`, `horas_orfas`, `horas_orfas_medidas`, `contar_orfas`, `tem_orfas` e `gravar_orfas`. A AST da ferramenta, com a declaração corrigida em memória, reconheceu também 64 escritas de fixture e 12 leituras em testes. As leituras reconhecidas estão em `app/escala/tests/test_razao_sobra_fonte.py:128`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:163`, `app/ponto/tests/test_lampada_acende_pela_batida.py:78,81` e `app/ponto/tests/test_razao_sobra_lavra.py:60,125,126,159,184,185`. `app/docs/RELATO.md:5711,7260` · `12e424d5f:app/escala/services/ata.py:82,108,140,146,152,158,347` · `bin/leitores_de_chave.py:770`

### 3. Leis herdadas

- **Fonte soberana e escritor único.** L-020 congela dia e DNA na célula e reserva a correção retroativa de cadastro à porta com trilha. L-061 e LEI-AKITA 1–2 mandam os consumidores lerem a lavra. L-007 e LEI-AKITA 7 exigem escritor canônico, tripwire e trilha do ato crítico. O desenho aplica isso ao par com `gravar_orfas`, inclusive na ata sintética. `app/docs/LEIS.md:65,71,95` · `CLAUDE.md:11,14,26,126` · `app/docs/PROMPTS.md:2577` · `app/docs/GLOSSARIO.md:11,12,34`
- **Forma e passagem.** CORTE-TIPO-SOMA distingue `NAO_LAVRADA` de `LAVRADA`, com lista e contagem juntas. O Expand admite `LEGADO_*` nomeado e contado. O CONTRACT estrito tem entrada própria, com o contador na frota em zero. INSTANTE-NA-FONTE reserva o fato temporal à fonte, e o corte A tira `orfas_instantes` deste item. `app/docs/PROMPTS.md:2184,2201,2207,2227,2929` · `app/docs/BACKLOG.md:2768,2776` · `app/docs/LEIS.md:148`
- **Semântica e prova.** L-084/L-085, o corte da saída válida e os cortes da RAZAO-DA-SOBRA conservam cadastro, dia do turno e identidade da ocorrência. L-125 conserva o chamado sem medida e dá precedência ao dia que o juiz declarou sem trabalho. L-099 dá dono ao desvio. L-110 exige RED pelo caso e usa o DIFF para medir impacto. L-092/L-113 e L-124 regem estoque, horizonte e exportação. `app/docs/LEIS.md:116,117,122,125,136,145,146,155,156` · `app/docs/BACKLOG.md:1242` · `app/docs/CORTES.md:658,659`

### 4. Contrato de entrada

| Campo | Contrato |
|---|---|
| **Fonte** | Para ler, `CelulaDia.ata` ou a foto do julgamento em curso da mesma célula. Para escrever, a lista final da linha da grade chega pela lavra. A grade também fornece a lista à ata sintética usada em memória. `app/escala/models.py:1787` · `app/ponto/services/cartorio.py:69,757,1525` · `app/escala/utils.py:2017,2208` |
| **Unidade** | Uma célula por colaborador e data. A lista conserva uma entrada por sobra, inclusive horas iguais. A contagem é o tamanho da lista lavrada. Em `razoes_orfas`, PK e instante identificam a ocorrência quando conhecidos. `app/escala/models.py:1846` · `app/ponto/services/cartorio.py:769,772` · `app/escala/orfa_classe.py:105` |
| **Universo** | Estoque de células, inclusive sem foto, vazio explícito e formas legadas. A lavra recebe as batidas apuráveis da janela do cartório. Para o DIFF, medir pela função real de cada leitor alcançado. O vigia de não lavrada passada separa `data < hoje` de hoje e futuro. `app/ponto/services/cartorio.py:1231,1244,1249` · `app/ponto/turnos.py:2907` · `app/docs/PROMPTS.md:2201,2210` · `app/docs/BACKLOG.md:2772` |
| **Exclusões** | Batida retratada fica fora da apuração. Borda já reivindicada pelo pareador e pausa que ocupou o slot `I` ficam fora da sobra. `dia['orfas']` na grade, `FuroDiario.orfas` e o contexto JSON de chamado são contratos próprios. A representação por instante da órfã da ata fica no passo 2. `app/ponto/turnos.py:2929` · `app/escala/utils.py:1942,1954,2175` · `app/escala/services/furos_diarios.py:22,136` · `app/ponto/portas/celula.py:1361` · `app/ponto/services/cluster_espurio.py:211` · `app/docs/BACKLOG.md:2082` |

### 5. Matriz de REDs descritos

| Caso | Cadastro e batidas | Resposta pela regra |
|---|---|---|
| **R1 — sem lavra** | Dia de trabalho com célula, sem batidas e sem julgamento. Rodar com ata `None` e com envelope só de precedência. | `NAO_LAVRADA` nos dois. A precedência sozinha não comprova uma foto de sobras. Em dia passado, o vigia acusa a lavra faltante. `app/docs/RELATO.md:3442` · `app/docs/BACKLOG.md:2772` · `app/ponto/portas/celula.py:1305` |
| **R2 — lavra com zero** | Cadastro 08:00–17:00, `E 08:00` e `S 17:00` atribuídas aos marcos. Lavrar duas vezes com os mesmos insumos. | `LAVRADA`, `[]` e `0`. Há foto, e a segunda lavra idêntica não emite nem salva. `app/docs/GLOSSARIO.md:34` · `app/escala/services/leitor_celula.py:186` · `app/ponto/portas/celula.py:1176` |
| **R3 — duas ocorrências no mesmo minuto** | Cadastro 08:00–17:00, par regular e duas sobras de PKs distintos às `02:00`, com segundos diferentes. | `LAVRADA`, duas entradas `02:00`, contagem `2`. A foto de razões conserva PKs e instantes distintos quando o horizonte a lavra. `app/ponto/services/cartorio.py:769,772,799,1497` · `app/escala/orfa_classe.py:105` |
| **R4 — saída na madrugada** | Cadastro 19:00–07:00, `E 19:00` em D e `S 07:00` em D+1, par fechado pelo juiz. | A saída cumpre o marco de D e fica fora da lista de sobras de D+1. `app/docs/LEIS.md:117` · `app/docs/BACKLOG.md:1242` · `app/escala/utils.py:2031,2175` |
| **R5 — só lista** | Dia de trabalho, sobra às `12:03`. Exercitar uma foto antiga e a cópia que a grade monta antes do pareador. | Na foto antiga, `LEGADO_SO_LISTA` preserva `12:03` e expõe a ausência da contagem pelo estado. Na cópia nova, o escritor já entrega `LAVRADA`, `['12:03']` e `1`. Cobrir também a equivalência do vigia que hoje depende da contagem. `app/docs/PROMPTS.md:2207` · `app/docs/RELATO.md:3442,7260` · `app/escala/utils.py:2017,2026` · `app/ponto/services/vigia_pareador_celula.py:74` |
| **R6 — só contagem** | Cadastro 08:00–17:00, ata antiga com `n_orfas=2` e sem horas recuperáveis na foto. | `LEGADO_SO_CONTAGEM`. A projeção que precisa mostrar ocorrências devolve `?`, `?`. O cluster em dia de trabalho fica sem medida de horas. `app/docs/PROMPTS.md:2207` · `app/escala/tests/test_t41_leitor_celula.py:74,89,93` · `app/ponto/services/cluster_espurio.py:25,29` |
| **R7 — sem chaves e descasada** | Dia de trabalho com lavra antiga demonstrada pelas lâmpadas, primeiro sem o par, depois com `['12:03']` e `2`. | `LEGADO_SEM_CHAVES` e `LEGADO_DESCASADA`, respectivamente, com contador por estado. No segundo caso, a projeção atual preserva `12:03` e completa com `?`. A próxima lavra autorizada forma o par pela lista que chegar da fonte. `app/docs/PROMPTS.md:2207` · `app/docs/BACKLOG.md:2776` · `app/escala/services/leitor_celula.py:205,211` · `app/ponto/services/cartorio.py:769,772` |
| **R8 — cluster e desconhecido** | Chamado vivo de 15 dias. Em dia de trabalho, comparar foto sem insumos, duas sobras em rajada com lâmpada apagada, e relavra com zero sobras. Repetir sem insumos em folga certa. | Em trabalho, os dois primeiros conservam o chamado e a relavra sem assinatura permite fechar. Na folga certa, o juiz de dia sem trabalho dá o lastro de fecho. `app/docs/LEIS.md:146` · `app/ponto/services/cluster_espurio.py:25,29,33,74` · `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:74,80,86,108` |
| **R9 — selos** | Reusar R1, R2 e R5. Em um leitor de produção, recolocar acesso cru por alias. Em outro mutante, reduzir o resultado a valor-verdade ou esconder o estado em fallback, inclusive via parâmetro. | O selo de fronteira e o selo do tipo mordem os respectivos mutantes. O contador de execução denuncia o sítio cru. Os leitores passam pelo método do estado nomeado. `app/docs/BACKLOG.md:2081,2208` · `app/docs/PROMPTS.md:2213,2577` · `app/docs/RELATO.md:7268` |

### 6. Padrão nomeado

**`Tagged union / sum type` (`TIPO-SOMA`)**. O escritor constrói a forma válida e o leitor discrimina o estado da foto. `Parallel Change / Expand-Contract` governa a passagem do estoque e dos leitores. A ordem de implantação está no próprio corte. `app/docs/GLOSSARIO.md:19,34` · `app/docs/PLANO-PADROES.md:49,50` · `app/docs/PROMPTS.md:2929`

### 7. Arquivos tocados × obras em voo

Refiz o cruzamento com o perímetro resultante do censo deste hash, usando os deltas próprios dos merges de ensaio `c4174eeab` e `f1f2707b9`. O perímetro direto são os nove arquivos leitores da tabela mais `app/escala/utils.py`. A porta de persistência e a catraca de linhas entram na conferência da integração. O diff final do construtor **[nao verificado]**. `app/docs/RELATO.md:438,439` · `app/escala/utils.py:2017` · `app/ponto/portas/celula.py:1103,1153,1312` · `app/core/tests/test_medida_turno_do_par.py:128,205`

| Obra em voo | Cruzamento refeito |
|---|---|
| **E4B-SCA-25-COBRANCA-INDEVIDA** | **2 arquivos em comum no perímetro direto**, `app/chamados/juizes.py:570` e `app/ponto/services/cartorio.py:757`. A E4B também toca os dois arquivos de integração, `app/ponto/portas/celula.py:1153` e `app/core/tests/test_medida_turno_do_par.py:205`. A coincidência direta já impõe série. O APROVA c46 caducou na troca de árvore, e a recertificação está registrada. `app/docs/RELATO.md:427,439,451` · `app/docs/PROMPTS.md:3582` |
| **CURA-DE-FASE-NO-OP-APOS-FALHA** | **0 na fatia 1**. O delta toca `app/colaboradores/services/vinculo.py:324`, `app/escala/tests/test_cura_de_fase_virada_data.py:155` e `app/ponto/tests/test_cadastro_futuro_c3.py:128`. A fatia 2 tem `app/escala/signals.py:69,123` como alvo registrado e abre depois da E4B. O delta da fatia 2 **[nao verificado]**. `logs/CURA-DE-FASE-NO-OP-APOS-FALHA/construtor_c1/r.md:4` · `app/docs/RELATO.md:438` · `app/docs/PROMPTS.md:3582` |
| **FERIADO-L097-HERANCA-D1** | **0 no recorte em voo de prova e frota**. A herança já está no main pela RAMO2. Os testes vigentes são `app/ponto/tests/test_feriado_um_juiz_porta.py:1253` e `app/ponto/tests/test_ramo2_heranca_vao.py:123,377`. O passo despachado é `fecha_c1`, com delta de produção zero registrado. `app/docs/RELATO.md:435,453,466` · `logs/FERIADO-L097-HERANCA-D1/resto_c1/r.md:12,17` |

### 8. Perguntas de lei

**0 — abre pelo filtro de lei.** A trava restante é a sequência da E4B. A aplicação de LEI-SO-QUANDO-NOVA fica registrada pelos temas examinados. `CLAUDE.md:180` · `app/docs/BACKLOG.md:1983` · `app/docs/RELATO.md:3449`

- **Foto vazia, precedência e legado.** L-020 não responde porque fixa a autoridade e a vigência da célula. L-007 não responde porque fixa quem escreve. CORTE-TIPO-SOMA, TIPO-ITEM3-NAO-LAVRADA e TIPO-ITEM3-LEGADO respondem pela forma e pelos estados. A evidência histórica de estoque está em `app/docs/RELATO.md:3449`, com a limitação de schema em `app/docs/RELATO.md:3442`. `app/docs/LEIS.md:65,71` · `app/docs/PROMPTS.md:2201,2207,2929`
- **Instante e chave paralela.** L-085 não responde porque atribui a jornada ao dia de início, sem definir a chave da ata. L-061 não responde porque define de onde o consumidor lê. INSTANTE-NA-FONTE, o corte A e a ordem da CADEIA respondem pelo escopo. `app/docs/LEIS.md:95,117` · `app/docs/PROMPTS.md:2184,2227` · `app/docs/BACKLOG.md:2082,2768`
- **Nome dos métodos, instrumentação e encaixe da cópia sintética.** L-123 não responde porque exige um padrão conhecido para a cura. CORTE-TIPO-SOMA e o desenho já fixam esse padrão e a obrigação de passar pelo escritor. As assinaturas e a integração são definição técnica de PARADA 5. O DIFF desta árvore e os dois selos da implementação futura estão **[nao verificado]**. `app/docs/LEIS.md:144` · `app/docs/PROMPTS.md:2577,2929,3028` · `app/docs/RELATO.md:3442`

## 06/12 14:38 · sessao 276a7bc21dbe · REMEDE-BECOS-0612 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: ajustar os marcadores do BECOS e repetir 11 e 12 na mesma sombra carimbada | onde: logs/REMEDE-BECOS-0612/c11/sombra.out:3, logs/REMEDE-BECOS-0612/c12/sombra.out:3  
leis lidas: LEI-AKITA 2, 8 e 9 (`CLAUDE.md:14`, `CLAUDE.md:29`, `CLAUDE.md:31`), L-033 e L-077 (`app/docs/LEIS.md:81`, `app/docs/LEIS.md:104`).

As duas competências abortaram com `rc=1` antes das linhas nominais. Na árvore do hash pedido, a guarda de `template_marcado()` espera uma ocorrência de cada trecho. A resposta do modal agora usa `resposta.resposta_colab`, o formulário de conferência começa com `method="post" action=`, e a resposta do cartão local agora usa `resposta.resposta_display`. Conferi por leitura que cada um dos três trechos atuais ocorre uma vez. A repetição após esse ajuste e a comparação caso a caso seguem [nao verificado]. `logs/REMEDE-BECOS-0612/c11/r.rc:1`, `logs/REMEDE-BECOS-0612/c12/r.rc:1`, `logs/INVENTARIO/BECOS/becos.py:235`, `logs/INVENTARIO/BECOS/becos.py:248`, `app/templates/chamados/partials/modal_fio.html:176`, `app/templates/chamados/partials/modal_fio.html:222`, `app/templates/chamados/partials/_pergunta_card.html:36`.

| Competência e empresa | a | b | c | d | e | e retido pelo fechamento | e retido na retratação | f | Fonte |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 11, emp2, 28/11 | 93 | 339 | 2 | 494 | 0 | 40 | 14 | 6 | `logs/INVENTARIO/BECOS/sombra2.out:3`, `:97`, `:437`, `:440`, `:935`, `:936`, `:977`, `:992` |
| 11, emp3, 28/11 | 10 | 69 | 1 | 82 | 0 | 8 | 4 | 0 | `logs/INVENTARIO/BECOS/sombra2.out:999`, `:1010`, `:1080`, `:1082`, `:1165`, `:1166`, `:1175`, `:1180` |
| 11, emp4, 28/11 | 0 | 1 | 0 | 3 | 0 | 0 | 0 | 0 | `logs/INVENTARIO/BECOS/sombra2.out:1181`, `:1182`, `:1184`, `:1185`, `:1189`, `:1190`, `:1191`, `:1192` |
| 11 e 12 parcial, emp2/3/4, 06/12 | — | — | — | — | — | — | — | — | [nao verificado]. As duas execuções abortaram. `logs/REMEDE-BECOS-0612/c11/sombra.out:3`, `logs/REMEDE-BECOS-0612/c12/sombra.out:3` |

## 1. Tela e autoridade

- **`/ponto/fechamento/?empresa=<pk>&mes=<mes>&ano=2026`** chama `ponto.views.fechamento_mensal`. A view lê `universo_da_competencia`, carrega os `FechamentoMensal` e chama `montar_resumos`. Renderiza `ponto/fechamento.html`, que inclui `_fech_linha.html` na coluna **Prontidao**. `/ponto/fechamento/linhas/` usa o mesmo construtor e a mesma parcial de linha. `app/config/urls.py:29`, `app/ponto/urls.py:28`, `app/ponto/urls.py:29`, `app/ponto/views.py:1125`, `app/ponto/views.py:1145`, `app/ponto/views.py:1167`, `app/ponto/views.py:1183`, `app/ponto/views.py:1211`, `app/ponto/views.py:1115`, `app/templates/ponto/fechamento.html:255`, `app/templates/ponto/fechamento.html:268`, `app/templates/ponto/_fech_lote.html:8`.
- **Percentual e tique.** `montar_resumos` chama `folha.export.prontidao` para o percentual mensal. Essa função lê o previsto gravado ou a grade de `grade_do_fechamento`, que lê `CelulaDia` e sua ata. O tique vem de `classificar_export`, via `_folha_do_juiz`. Se `pront.cego`, a coluna exibe `sem vigencia` e o ramo do tique e da pílula fica oculto. `app/core/juizes.py:338`, `app/ponto/services/fechamento_lista.py:77`, `app/ponto/services/fechamento_lista.py:89`, `app/ponto/services/fechamento_lista.py:104`, `app/folha/export.py:1147`, `app/folha/export.py:1167`, `app/folha/export.py:1217`, `app/folha/export.py:329`, `app/templates/ponto/_fech_linha.html:5`.
- **Pendência por dia.** A coluna mostra um resultado por colaborador e competência. Para atribuir `furo_espelho` ao dia, a cadeia é `classificar_export` → `motivos_retencao_espelho` → **`motivos_retencao_celula`** → `_dias_sem_decisao`. A própria função devolve data e motivo com `com_dias=True`. Ela lê o veredito lavrado da `CelulaDia`, as condições de dia sem decisão e as isenções, incluindo a L-033. O escritor de veredito, protestos e ata é `lavrar_veredito`. `app/folha/export.py:1084`, `app/folha/export.py:1435`, `app/folha/export.py:1298`, `app/folha/export.py:1326`, `app/folha/export.py:1364`, `app/folha/export.py:1415`, `app/ponto/portas/celula.py:1132`.
- **Bloqueio de aprovação.** O botão e o contador `Sem ancora` leem `travas_aprovacao` via `trava_do_grupo`. O badge `Pendente` da coluna **Status** vem do estado do fechamento mensal. O painel lateral `/ponto/fechamento/painel/` lê `fechamento_lido`, justificativas e ausências. `app/folha/export.py:934`, `app/ponto/views.py:44`, `app/ponto/views.py:1200`, `app/templates/ponto/_fech_linha.html:52`, `app/ponto/urls.py:30`, `app/ponto/views.py:1020`, `app/ponto/views.py:1036`.

## 2. O que cada família implica na tela

| Família | O que o BECOS mede | O que o fechamento conta no mesmo colab/dia |
|---|---|---|
| **a** | Dia que retém por `furo_espelho`, sem chamado vivo de alcance e sem pergunta viva visível nas superfícies consultadas. `logs/INVENTARIO/BECOS/becos.py:385`, `:398`, `:413` | **Sim, no retentor diário.** O BECOS parte do mesmo `classificar_export` e do mesmo `motivos_retencao_celula`. Na coluna, a retenção aparece agregada em `espelho` quando o ramo da folha é visível. `app/folha/fora_da_folha.py:124`, `:150`, `:163`, `app/templates/ponto/_fech_linha.html:5`. |
| **b** | Pergunta viva sem chamado vivo no destino nem no contêiner. `logs/INVENTARIO/BECOS/becos.py:568`, `:573`, `:580` | **Só conta se o retentor devolver aquele dia.** A ausência de chamado vivo não é entrada do retentor. `app/folha/export.py:1390`, `:1415`. |
| **c** | Pergunta respondida e viva que segura o fecho do chamado, com par visível para o gestor e sem ação disponível no recorte da sonda. `logs/INVENTARIO/BECOS/becos.py:433`, `:449`, `:461` | **Só conta se o retentor devolver aquele dia.** A guarda do fecho do chamado e as ações do gestor são independentes da retenção de folha. `app/folha/export.py:1084`, `:1415`. |
| **d** | Pergunta viva com âncora terminal. Pode coincidir com **b**. `logs/INVENTARIO/BECOS/becos.py:568`, `:579` | **Só conta se o retentor devolver aquele dia.** A âncora terminal, por si, não decide o veredito lavrado da célula. `app/folha/export.py:1424`. |
| **e**, incluindo os dois subgrupos | Chamado vivo de premissa morta, sem evento pendente para o colaborador. A sonda passa por `retencao_da_retratacao` e `reconciliaria()` para classificar o caso. `logs/INVENTARIO/BECOS/becos.py:487`, `:496` | **Só conta se houver retenção própria daquele dia.** `e_retido_pelo_fechamento` é o nome dado pela sonda a `reconciliaria=False`. A trava da tela vem de `classificar_export`. `logs/INVENTARIO/BECOS/becos.py:499`, `app/folha/export.py:934`, `:1415`. |
| **f** | Linha do último `RetratoFolha` gravado com dono `sem_acao_disponivel` ou `sem_leitura_sistema`. O `dd/mm` impresso é a menor data de `datas`. `logs/INVENTARIO/BECOS/becos.py:521`, `:533` | **Depende da leitura atual de cada data.** O retrato guarda datas de `furo_espelho` ou de `ferias_com_batida`. A coluna lê a classificação atual, e o dono gravado no retrato não decide sua pílula. `app/folha/retrato_folha.py:1231`, `:1240`, `app/ponto/services/fechamento_lista.py:77`, `:104`. |

## 3. Bloco `tela.py` para o `r.md`

A sonda imprime uma projeção por data da coluna mensal. `pronto` registra o tique do TXT. `pendencia` registra um motivo atribuído ao dia pela autoridade. `bloqueado` registra um motivo mensal, e `trava_lote=` registra a primeira trava do lote para fechamento aberto. Em `sem_vigencia`, `retentor=` indica retenção diária presente por trás da pílula oculta. Os totais contam linhas nominais de toda a janela da empresa, inclusive na competência 12 parcial, como no recorte do BECOS. `app/templates/ponto/_fech_linha.html:5`, `app/folha/export.py:995`, `app/folha/export.py:1308`, `app/ponto/views.py:1200`, `logs/INVENTARIO/BECOS/becos.py:549`.

O bloco destina-se a `bash bin/sonda_leitura.sh --sombra tela.py`. Nesta sessão consultei os recibos existentes. O envelope regrava o env-file, aplica comandos de catálogo, cria um temporário e acrescenta a trilha, ações vedadas para esta sessão. Execução Django do bloco [nao verificado]. `bin/sonda_leitura.sh:94`, `:126`, `:140`, `:157`, `:216`, `:239`, `:248`.

```python
import logging
import sys
from datetime import timedelta

sys.dont_write_bytecode = True


def parar(arquivo, linha, motivo):
    _, separador, relativo = arquivo.rpartition("/app/")
    fonte = "app/" + relativo if separador else arquivo.rsplit("/", 1)[-1]
    print(f"TELA|ABORTOU|{fonte}:{linha}|{motivo}", flush=True)
    raise SystemExit(1) from None


class FalhasSemDados:
    def __enter__(self):
        self.anterior = logging.getLogRecordFactory()

        def fabrica(*args, **kwargs):
            registro = self.anterior(*args, **kwargs)
            arg = registro.args if isinstance(registro.args, tuple) else ()
            sinal = (registro.name, arg[0] if arg else None)
            if sinal != ("chamados.materializacao", "tipo_marco_divergente") and (
                registro.levelno >= logging.ERROR
                or (registro.exc_info and registro.exc_info[0])
            ):
                parar(registro.pathname, registro.lineno, "erro_do_leitor")
            registro.msg, registro.args = "", ()
            registro.levelno = logging.NOTSET - 1
            return registro

        logging.setLogRecordFactory(fabrica)

    def __exit__(self, tipo, erro, quadro):
        logging.setLogRecordFactory(self.anterior)
        if tipo is None or (tipo is SystemExit and erro.code == 1):
            return False
        while quadro.tb_next is not None:
            quadro = quadro.tb_next
        parar(quadro.tb_frame.f_code.co_filename, quadro.tb_lineno, tipo.__name__)


def estado_da_coluna(pront, folha, motivo_dia):
    # Projecao dos retornos em ponto/_fech_linha.html:5-26.
    if pront is None:
        return "sem_calculo", "sem_fechamento"
    if pront["cego"]:
        motivo = pront["motivo"]
        if motivo_dia:
            motivo += ",retentor=" + motivo_dia
        return "sem_vigencia", motivo
    if folha["entra"] is True:
        return "pronto", "entra_txt"
    if folha["entra"] is None:
        return "nao_medido", folha["motivo"]
    if motivo_dia:
        return "pendencia", motivo_dia
    if folha["motivo_juiz"] == "furo_espelho":
        return "sem_pendencia_diaria", "mensal=furo_espelho"
    return "bloqueado", "mensal=" + folha["motivo_juiz"]


with FalhasSemDados():
    from django.conf import settings
    from django.db import connection
    from django_tenants.utils import schema_context

    from colaboradores.models import Empresa
    from folha.export import dias_ferias_com_batida, janela_competencia, motivos_retencao_celula
    from ponto.models import FechamentoMensal
    from ponto.services.fechamento import universo_da_competencia
    from ponto.services.fechamento_lista import montar_resumos
    from ponto.views import trava_do_grupo

    if getattr(settings, "HASNER_SOMBRA", False) is not True:
        parar("/app/config/settings/sombra.py", 60, "HASNER_SOMBRA_ausente")
    db = connection.settings_dict
    if (db["NAME"], db["HOST"], db["USER"]) != ("sombra", "sombra_db", "leitor"):
        parar("sonda_leitura.sh", 94, "conexao_fora_da_sombra_leitor")
    if connection.in_atomic_block or not connection.get_autocommit():
        parar("sonda_leitura.sh", 239, "sonda_exige_transacao_propria")

    ano = 2026
    saida = []
    total = 0
    with schema_context("juliani"):
        connection.set_autocommit(False)
        try:
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                cursor.execute(
                    "SELECT current_database(), current_user, current_schema(), "
                    "current_setting('transaction_read_only'), "
                    "current_setting('transaction_isolation')"
                )
                if cursor.fetchone() != ("sombra", "leitor", "juliani", "on", "repeatable read"):
                    parar("sonda_leitura.sh", 239, "banco_role_schema_ou_transacao_incorretos")

            for mes in (11, 12):
                for emp in (2, 3, 4):
                    empresa = Empresa.objects.get(pk=emp)
                    ini, fim = janela_competencia(empresa, mes, ano)
                    qs = universo_da_competencia(mes, ano, emp)
                    fechs = FechamentoMensal.objects.filter(
                        mes=mes, ano=ano, colaborador__in=qs
                    ).select_related("colaborador", "colaborador__posto",
                                     "colaborador__empresa", "aprovado_por")
                    resumos, _ = montar_resumos(
                        qs, {f.colaborador_id: f for f in fechs}, mes, ano, emp
                    )
                    ferias = dias_ferias_com_batida(
                        empresa, mes, ano,
                        [r["colaborador"] for r in resumos
                         if (r["folha"] or {}).get("motivo_juiz") == "ferias_com_batida"],
                    )
                    n = 0
                    for r in sorted(resumos, key=lambda resumo: resumo["colaborador"].pk):
                        colab, fech, pront, folha = (
                            r["colaborador"], r["fechamento"], r["pront"], r["folha"] or {}
                        )
                        dias = {}
                        if folha.get("motivo_juiz") == "furo_espelho":
                            _, retidos = motivos_retencao_celula(colab, ini, fim, com_dias=True)
                            dias = {item["data"]: item["motivo"] for item in retidos}
                        elif folha.get("motivo_juiz") == "ferias_com_batida":
                            dias = {dia: "ferias_com_batida" for dia in ferias[colab.pk]}

                        trava = (
                            trava_do_grupo(r["travas"]) if fech and fech.status == "aberto"
                            else None
                        )
                        for delta in range((fim - ini).days + 1):
                            dia = ini + timedelta(days=delta)
                            estado, motivo = estado_da_coluna(pront, folha, dias.get(dia))
                            if pront is not None and not pront["cego"]:
                                motivo += f",pct={pront['pct']}"
                            if trava:
                                motivo += f",trava_lote={trava}"
                            saida.append(
                                f"TELA|{mes}|emp={emp}|col{colab.pk}|{dia:%d/%m}|{estado}|{motivo}"
                            )
                            n += 1
                    saida.append(f"TELA|{mes}|emp={emp}|total={n}")
                    total += n
        finally:
            connection.rollback()
            connection.set_autocommit(True)

    for linha in saida:
        print(linha)
    print(f"TELA|FIM|{total} linhas")
```

## 4. Cruzamento e critério de divergência

1. **Valide os recibos antes do cruzamento.** Exija `rc=0`, `BECO|FIM|…` para cada competência e `TELA|FIM|…` para a sonda da tela. Leia a competência do diretório `c11` ou `c12`, pois a linha nominal `BECO` omite o mês da competência. Faça a junção pela chave `(competência, empresa, colab_pk, dd/mm)`. Preserve família e referência de cada BECO, pois a mesma chave pode ter várias perguntas ou famílias. Em **c**, `total` conta referências distintas. `logs/REMEDE-BECOS-0612/c11/becos.py:134`, `logs/REMEDE-BECOS-0612/c12/becos.py:134`, `logs/INVENTARIO/BECOS/becos.py:652`, `:655`, `:662`, `:679`.
2. **Para f, abra `datas` e cruze cada data.** Use `dias_sem_porta` e `dias_sem_leitura` para identificar o que o retrato afirmou sobre cada dia. Trate `datas=null`, dia `-`, `NAO_MEDIDA` e chave ausente na tela como [nao verificado] para a comparação diária até esclarecer a cobertura. Confira `lavrado_em` e o motivo gravado antes de atribuir uma diferença à tela. Para férias, a autoridade distingue dia civil da batida e dia do turno. `logs/INVENTARIO/BECOS/becos.py:515`, `:521`, `:539`, `:649`, `:667`, `app/folha/retrato_folha.py:1240`, `app/folha/export.py:478`, `:995`.
3. **Conte divergência quando as duas leituras respondem à mesma pergunta sobre a mesma data e discordam.** Em **a**, a sonda afirma retenção diária e fornece o motivo. Compare com `pendencia` e seu código. `sem_vigencia` com `retentor=` igual comprova retenção com pílula oculta, uma divergência de exibição. Um motivo mensal em outro dia, percentual abaixo de 100 ou `trava_lote=` sozinho não prova pendência naquela data. Em **b/c/d/e**, a coexistência ou ausência de pendência mede sobreposição. Em **f**, uma mudança desde a lavra pede confronto com o motivo do retrato antes de virar divergência da tela. Cada divergência confirmada vai para a fatia 3 de `BECO-FIO-FECHADO-CELULA-ABERTA`, com as duas linhas e suas fontes. `logs/INVENTARIO/BECOS/becos.py:422`, `:495`, `:568`, `app/templates/ponto/_fech_linha.html:5`, `app/folha/export.py:1308`, `logs/REMEDE-BECOS-0612/aval_remede_becos_0612_1435.txt:1`.

## 06/12 14:34 · sessao 1b76e90670c5 · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: fechar o DIFF por dono da comp 10 e registrar o aviso DP cabível | onde: app/docs/BACKLOG.md:2298, app/docs/RELATO.md:430, app/docs/RELATO.md:435
leis lidas: HERANCA-PELO-CINCO, CINCO item 1, RAMO2-LEI-A e GUARDA-10-B (app/docs/PROMPTS.md:3579,3462,3401,2967), L-085, L-092, L-097, L-099 e L-113 (app/docs/LEIS.md:117,125,115,122,155–156), DINHEIRO 1–2 (.claude/skills/dinheiro-e-exportacao/SKILL.md:15–39).

**1. Os dois xfail históricos.** O RELATO identifica os dois pelo nome. Na árvore fornecida, ambos têm cobertura por testes normais. (app/docs/RELATO.md:2953, app/ponto/tests/test_feriado_um_juiz_porta.py:1253–1257,1280–1283)

- `test_regra_c2_dois_turnos_feriado_em_D1_paga_o_feriado_6x1` foi substituído por `test_RED_c2_feriado_em_D1_herda_a_folga_comum_de_D_com_vao_de_5h`. Exige **zero HE100-feriado** e duas pendências de 240 min, ambas em D. (app/docs/RELATO.md:15,2953, app/ponto/tests/test_feriado_um_juiz_porta.py:1253–1257)
- `test_regra_c2_troca_12x36_para_6x1_feriado_em_D1_paga_o_feriado_6x1` perdeu o `expectedFailure` e exige **4 h de HE100-feriado** na troca em que o par de D+1 fica na fatia do vínculo 6x1. (app/docs/RELATO.md:2953, app/ponto/tests/test_feriado_um_juiz_porta.py:1226–1237,1280–1283)

O `certifica_c1` está registrado como **verde em `db1a660ae`**, e os dois módulos são idênticos aos da árvore fornecida, `280ba174`. Execução no próprio `280ba174` e confirmação de que ele é o HEAD vivo do `main` [nao verificado]. (app/docs/RELATO.md:448,459, app/ponto/tests/test_feriado_um_juiz_porta.py:1253,1281, app/ponto/tests/test_ramo2_heranca_vao.py:123)

**2. Comp 11/2026 J.A.** A lista publicada tem **uma linha**. Os PKs 297 e 922 são reflexo DSR de RAMO2, e 82 e 215 também são RAMO2-ESTRUTURA. A conferência direta dos logs brutos ficou [nao verificado]. (app/docs/RELATO.md:430,435)

| Empresa | PK | Rubrica | Delta | Jornada |
|---|---:|---|---:|---|
| 2 | 174 | HE100-feriado | **−62,675 min** | D 14/11, D+1 15/11, `d_folga=0`. (app/docs/RELATO.md:430) |

**3. Comp 10/2026.** A atribuição colhida identifica o PK **297 / reflexo DSR** como **RAMO2-ESTRUTURA**. Os 15 PKs de HE100-feriado vieram de **gravado × motor atual**. Zero de linhas próprias no `delta_c4` completo [nao verificado]. (app/docs/RELATO.md:435–436,448,1006)

A guarda contém só **09/2026**. A comp 10 saiu pela GUARDA-10-B e foi classificada como **paga à mão, sem TXT**. Havendo impacto desta obra, o rito pede **DIFF publicado antes do ato de frota** e aviso ao DP com **pago à mão e devido recalculado**. Há registros de DIFF/lista da GUARDA-10-B e de aviso do RAMO2. DIFF e aviso próprios desta obra [nao verificado]. (app/ponto/services/fechamento.py:38–52, app/docs/PROMPTS.md:2967, app/docs/LEIS.md:155–156, app/docs/RELATO.md:430,3328,20425)

**4. Para marcar FECHADA.**

1. Vincular o verde de `db1a660ae` aos dois testes normais e à lista J.A. já publicada no RELATO. O pré-requisito FERIADO-L097-MOTOR consta como **NO AR**, e a herança já pousou pelo RAMO2 em `54f9b267e`. (app/docs/RELATO.md:430,448, app/docs/BACKLOG.md:2297–2298,2315)
2. Conferir a atribuição da comp 10 nos artefatos já gerados e publicar o DIFF próprio. Se der zero, registrar o zero. Se houver impacto, registrar os dois valores para o DP. Com os comprovantes, marcar a linha **FECHADA**. (app/docs/BACKLOG.md:2298, app/docs/RELATO.md:435–436, app/docs/LEIS.md:155–156)
3. **`!`** O fechamento documental dispensa novo aval de dinheiro. Qualquer ato que toque exportada está vedado pelo aval desta obra e teria de voltar ao Ronald. A ausência da comp 10 na guarda, por si só, não autoriza mexer no gravado pago. (app/docs/PROMPTS.md:3579, app/ponto/services/fechamento.py:38–52, .claude/skills/dinheiro-e-exportacao/SKILL.md:18–39)

## 06/12 14:32 · sessao 636a570f710a · CADEIA-DO-CONTRATO-20 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: passo 1, TIPO-NA-FONTE item 3, depois do pouso da E4B | onde: app/docs/BACKLOG.md:2082  
leis lidas: LEI-AKITA 1, 2, 5, 7, 8 e 13 (`CLAUDE.md:11`, `:14`, `:22`, `:26`, `:29`, `:39`), INSTANTE-NA-FONTE e CORTE-TIPO-SOMA (`app/docs/PROMPTS.md:2184`, `:2929`), DEPENDENCIA-PUXA e DOSSIE-ANTES-DO-CONSTRUTOR (`.claude/skills/fila-e-dossie/SKILL.md:32`, `:35`), arquivo em comum = série (`app/docs/PROMPTS.md:3582`).

**1. No ar e próximo passo.** No `main` `bb2883088`, **0 dos 4 passos estão NO AR**. O item 1 da obra `TIPO-NA-FONTE`, que é a ferramenta, pousou. O item 3, que é o **passo 1 da cadeia**, segue sem o acessor tipado. `RAZAO-DA-SOBRA` pousou em `c45e9d33a` e grava ocorrências com instante, mas a ata ainda grava `orfas` e `n_orfas` pela forma antiga. O passo 2 exige o passo 1 no ar, o LASTRO ainda está aberto e a célula segue vermelha. `app/docs/BACKLOG.md:2081`, `:2082`, `:2219`; `app/docs/RELATO.md:5711`, `:590`; `app/escala/orfa_classe.py:105`; `app/ponto/services/cartorio.py:769`, `:799`; `app/core/contratos_estruturais.py:265`.

A trava do **passo 1** é de sequência por arquivo em comum com **`E4B-SCA-25-COBRANCA-INDEVIDA`**. O aval coloca E4B primeiro e a CADEIA em segundo, com execução em série quando há arquivo comum. O `APROVA` da c46 caducou com a mudança da árvore de merge. A antiga dependência `A-TELA-DO-DIA-LE-UM-JUIZ` já pousou. O corte `TIPO-SOMA` e a medição do legado resolveram as questões de lei registradas para o item 3. A trava identificada é o pouso da E4B, sem lei pendente ou `!` identificado para o passo. `app/docs/BACKLOG.md:9`, `:1983`, `:2094`; `app/docs/PROMPTS.md:3582`, `:2929`; `app/docs/RELATO.md:427`, `:439`, `:3442`, `:3449`.

**2. As duas vermelhas do 18/20.** O gerador do HANDOFF lê R6, que traz 18/20. A conferência pela fonte usa `MATRIZ`, `verdes()` e `total()`. O `HANDOFF-SESSAO.md` versionado no snapshot é de 03/12 e ainda mostra 19/20. `bin/handoff_sessao.sh:221`, `:224`; `app/core/placar_estrutural.py:443`; `app/core/contratos_estruturais.py:1041`, `:1056`; `app/docs/HANDOFF-SESSAO.md:3`, `:34`.

| Célula vermelha | Fonte e dona no BACKLOG |
|---|---|
| `turno/marcos × um juiz por pergunta` | `verde=False` e `DIVIDA_DIA_DA_BATIDA` mantêm a célula vermelha. Dona: **`DIA-DA-BATIDA-JUIZ-UNICO`**. `app/core/contratos_estruturais.py:225`; `app/ponto/tests/test_contract_no_batida_date.py:506`, `:632`; `app/docs/BACKLOG.md:1909`. |
| `chamado × um juiz por pergunta` | A entrada usa o `verde=False` padrão de `C`. Dona: **`CADEIA-DO-CONTRATO-20`**, com o verde condicionado ao pouso de **`LASTRO-FAIXA-SEM-DEFAULT`**. `app/core/contratos_estruturais.py:62`, `:265`; `app/docs/BACKLOG.md:2082`, `:2219`; `app/docs/PROMPTS.md:2872`. |

**3. DEPENDENCIA-PUXA.** Para liberar a construção, a obra à frente é **`E4B-SCA-25-COBRANCA-INDEVIDA`**, já em voo e **com dossiê** em `logs/E4B-SCA-25-COBRANCA-INDEVIDA/DOSSIE/r.md:1`. Dentro da CADEIA, a entrega a puxar é **`TIPO-NA-FONTE` item 3**. A conferência local encontrou as pastas de retomada citadas no RELATO e constatou que `logs/TIPO-NA-FONTE/DOSSIE/` está ausente. `.claude/skills/fila-e-dossie/SKILL.md:32`, `:35`; `app/docs/BACKLOG.md:9`, `:2081`, `:2082`; `app/docs/RELATO.md:3446`, `:439`.

**4. Arquivos em comum.** Cruzei os 23 arquivos da última cópia registrada do TIPO, `12e424d5f`, com os deltas das voltas em voo. O perímetro do passo 1 refeito sobre o `main` atual fica **[nao verificado]**. `app/docs/RELATO.md:5711`.

| Obra em voo | Interseção com o passo 1 |
|---|---|
| `E4B-SCA-25-COBRANCA-INDEVIDA` | **4** — `app/chamados/juizes.py`, `app/core/tests/test_medida_turno_do_par.py`, `app/ponto/portas/celula.py`, `app/ponto/services/cartorio.py`. `app/docs/RELATO.md:439`, `:451`, `:5711`. |
| `CURA-DE-FASE-NO-OP-APOS-FALHA` | **0** na fatia 1. `app/docs/RELATO.md:438`; `logs/CURA-DE-FASE-NO-OP-APOS-FALHA/construtor_c1/r.md:4`. |
| `HOLERITE-ZIP-MATRICULA` | **0** no delta próprio do comboio. `app/docs/RELATO.md:428`; `logs/HOLERITE-ZIP-MATRICULA/final/laudo_c3.md:12`. |
| `E4C-F8-FILA-POS-POUSO` | **0** no delta próprio do comboio. `app/docs/RELATO.md:428`; `logs/E4C-F8-FILA-POS-POUSO/final/laudo_c25.md:6`. |
| `FERIADO-L097-HERANCA-D1` | **0** no recorte em voo de prova e frota. A herança já está no `main` pela RAMO2. `app/docs/RELATO.md:435`, `:453`, `:466`. |

Na **base histórica do passo 3** (`f3ebd821b`), o cruzamento com a E4B também dá **4** — `app/core/tests/test_medida_turno_do_par.py`, `app/ponto/services/ausencia.py`, `app/ponto/services/cartorio.py`, `app/ponto/services/fechamento.py`. A interseção da base refeita fica **[nao verificado]**. `app/docs/RELATO.md:439`, `:5643`; `app/docs/BACKLOG.md:2082`.

## 06/12 14:32 · sessao edc6ec32c27f · - · - · origem=Ronald (tmux)

**Interseções do passo 1.** Comparei o diff da última cópia registrada de TIPO-NA-FONTE item 3, `12e424d5f`, com os diffs das voltas em voo. A interseção da implementação refeita fica [nao verificado]. [RELATO.md:5711](/home/ronald/codex_ws/bb2883088f2dcb20d4b4804b8c28a720aa720964/app/docs/RELATO.md:5711)

- **E4B-SCA-25-COBRANCA-INDEVIDA c46**, `03a32a4b2`: `app/chamados/juizes.py`, `app/core/tests/test_medida_turno_do_par.py`, `app/ponto/portas/celula.py` e `app/ponto/services/cartorio.py`. [RELATO.md:427](/home/ronald/codex_ws/bb2883088f2dcb20d4b4804b8c28a720aa720964/app/docs/RELATO.md:427)
- **CURA-DE-FASE-NO-OP-APOS-FALHA**, fatia 1 `b13b9d188`: zero em comum de três arquivos tocados. [r.md:4](/home/ronald/saas-hasner/logs/CURA-DE-FASE-NO-OP-APOS-FALHA/construtor_c1/r.md:4)
- **HOLERITE-ZIP-MATRICULA** e **E4C-F8-FILA-POS-POUSO**: zero em comum nos diffs de pouso `7383d9244..9441853e1` e `9441853e1..8d0c53435`. [laudo_c3.md:12](/home/ronald/saas-hasner/logs/HOLERITE-ZIP-MATRICULA/final/laudo_c3.md:12), [laudo_c25.md:6](/home/ronald/saas-hasner/logs/E4C-F8-FILA-POS-POUSO/final/laudo_c25.md:6)
- **FERIADO-L097-HERANCA-D1**: zero em comum no recorte de prova e frota em voo. A implementação já está no main pelo RAMO2, `54f9b267e`. [RELATO.md:453](/home/ronald/codex_ws/bb2883088f2dcb20d4b4804b8c28a720aa720964/app/docs/RELATO.md:453), [r.md:14](/home/ronald/saas-hasner/logs/FERIADO-L097-HERANCA-D1/resto_c1/r.md:14)

O pré-requisito da ordem atual é E4B, que tem [DOSSIE/r.md:1](/home/ronald/saas-hasner/logs/E4B-SCA-25-COBRANCA-INDEVIDA/DOSSIE/r.md:1). A cópia histórica do passo 3 LASTRO, `f3ebd821b`, cruza a E4B em `app/core/tests/test_medida_turno_do_par.py`, `app/ponto/services/ausencia.py`, `app/ponto/services/cartorio.py` e `app/ponto/services/fechamento.py`. A base refeita fica [nao verificado]. [PROMPTS.md:3582](/home/ronald/codex_ws/bb2883088f2dcb20d4b4804b8c28a720aa720964/app/docs/PROMPTS.md:3582), [RELATO.md:5643](/home/ronald/codex_ws/bb2883088f2dcb20d4b4804b8c28a720aa720964/app/docs/RELATO.md:5643)

## 06/12 14:24 · sessao ae77fc1468f2 · FILA-QUE-ANDA-0612-1420 · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: acertar RAIAS e conferir os diffs das arvores de pouso | onde: app/docs/BACKLOG.md:9, app/docs/RELATO.md:1, app/docs/RELATO.md:430

leis lidas: L-001, L-007, L-105, L-110, L-111, L-113, L-120 e L-123 (app/docs/LEIS.md:59, :65, :131, :136, :137, :155, :141, :144), escopo literal e zona `!` (CLAUDE.md:31, :119, :170), PACOTE e aval literal (app/docs/PROMPTS.md:3574, :3582).

item 1: nao executa -- O DESENHO transcreve literalmente a opção (b), inclusive “a falha nunca fica muda”. A fatia 1 fica na porta de vínculo e exige opus final NOVO após o aval. O RELATO registra `b13b9d188`, árvore de merge-teste `8ffed6bc` e escopo OK. Se o diff tocar `app/escala/signals.py`, excede a fatia 1. O diff da última volta e o APROVA posterior ao aval estão [nao verificado] (app/docs/PROMPTS.md:3582, app/docs/RELATO.md:10, :429, :430).

item 2: nao executa -- O RELATO registra APROVA com ERRO-BOBO para HOLERITE c2 `6d59b6481` e E4C-F8 c24 `a65339cab2ba`. Registra HOLERITE sem `bin/` nem migrations e E4C-F8 sem `bin/`. Migrations na c24, arquivo em comum, toque em `app/folha/export.py` e efeito em competência exportada estão [nao verificado]. O BECO veda mexer em export nesta volta. O comboio prevê uma inteira e pousos em sequência, com opus final NOVO por obra nas árvores recompostas. O HOLERITE já aparece recomposto em `2e8a9921` (app/docs/RELATO.md:1, :431, :628, :639, bin/disjuntor.py:2235, :2240, app/docs/PROMPTS.md:3574).

item 3: nao executa -- Item vazio segundo o RELATO, que registra o pouso do INVENTARIO-GERADOR c20 às 14:03, merge `9a7f3eb14`, com o LIBERA das 13:05. O laudo original e a confirmação por `git log` no hash estão [nao verificado] (app/docs/PROMPTS.md:3577, app/docs/RELATO.md:2, :14, :424).

item 4: nao executa -- O RELATO atribui ao c8 APROVA com `ERRO-BOBO` para `1c33ed9c` e registra recusa B3 com a pergunta ainda aberta. Laudo original [nao verificado]. O aval diz “REGEN depois do opus” e omite “libera B3”. No código, a via manual lê `DESENHO <obra>` no topo, com lei válida, pergunta, `arquivo:linha` existente e registro posterior ao disparo. A via automática exige opus final independente e posterior, `ERRO-BOBO` com motivo e árvore comprovada. Se houver reprovação tratada como DESENHO, exige também `RESPONDIDA por <aval>` posterior, sem pergunta aberta, e opus aberto e aprovado depois do aval. `_aprovacao_que_solta` aparece em comentário. A lógica está em `_selo_do_handback` e `_candidata_solta` (app/docs/PROMPTS.md:3582, app/docs/RELATO.md:9, :41, :466, bin/disjuntor.py:681, :804, :964, :1671, :1731, :1780, :2183).

item 5: nao executa -- O marcador aponta para 1420 e a tabela dá a 1210 como substituída. Das oito obras, faltam dois IDs literais no bloco OBRAS. A etapa 20/20 consta como `CADEIA-DO-CONTRATO-20` no BACKLOG e na GRADE. `ORACULO-E6-43-DEFEITOS` tem linha na GRADE. As outras seis têm linha em OBRAS. A linha do MOTOR define a fatia 1 PAR e diz “aval motor so ESTE escopo”, aplicável à zona `!` de `ponto/motor_calculo_v2.py`. A leitura da linha 9 pelo código produz uma única raia `PRODUTO`: `INSTRUMENTO=` e `PAREI=` ficam colados ao ID de CURA, e `O243` cai em `PRODUTO` (app/docs/BACKLOG.md:8, :9, :718, :1654, :1912, :1983, :1984, :2082, :2467, :2473, :2532, :2552, :2847, app/docs/GRADE-MESTRA.md:125, :303, CLAUDE.md:119, :170, bin/rc_sem_colher.py:501).

item 6: nao executa -- O aval traz 14:20, mas o RELATO anota recebimento às 14:15 e o BACKLOG registra a troca do marcador às 14:15. O BACKLOG também marca a adoção da 1210 às 12:06, ante 12:10 no literal. A CURA ainda remete ao aval substituído de 14:15 no BACKLOG e nas marcas `RESPONDIDA`. Se a espera do HOLERITE conta do APROVA, o `02:3x` do topo diverge do c2 registrado às 04:28. No recorte R1 citado, o ORÁCULO tem 18 de 54, enquanto o MOTOR tem 11, mais 2 da fatia DIA, de modo que “maior dona” para o MOTOR diverge desse recorte. O histórico do hash, a mudança no mesmo commit e a validação direta dos laudos e árvores estão [nao verificado] (app/docs/PROMPTS.md:3575, :3581, :3582, app/docs/BACKLOG.md:1983, :1984, :2842, app/docs/RELATO.md:1, :11, :12, :428, :440, :441, :639).

## 06/12 14:14 · sessao fe0fff5f9c52 · CURA-DE-FASE-NO-OP-APOS-FALHA · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: levar a fatia 1 ao opus final NOVO e exigir APROVA posterior ao aval antes do pouso | onde: app/docs/PROMPTS.md:3581, app/docs/RELATO.md:9  
leis lidas: L-001 (`app/docs/LEIS.md:59`), L-004 (`:62`), L-007 (`:65`), L-092 (`:125`), L-120 (`:141`), L-123 (`:144`), L-113 (`:155`).

**1. Escopo do diff.** Sim. O anexo tem três arquivos, com esta numeração no lado novo do patch:

- `app/colaboradores/services/vinculo.py:172–179, 321–335` — documenta o `atomic` e remove o `except` que engolia a falha da regeneração. O `@transaction.atomic` já existe na cópia em `app/colaboradores/services/vinculo.py:170`.
- `app/escala/tests/test_cura_de_fase_virada_data.py:155–217` e `app/ponto/tests/test_cadastro_futuro_c3.py:129–169` — cobrem falha antes e depois da reescrita, rollback, retomada e `NO_OP` após a cura.
- `app/escala/signals.py` fica fora do patch. Os dois tratamentos de exceção da fatia 2 estão em `app/escala/signals.py:69–77, 123–129`.

**2. Algo fora do aval?** Não no diff fornecido. A chamada da regeneração mantém o alvo, o intervalo, os argumentos e `_barrados`. A guarda da exportada segue na porta de célula. O recálculo e o juiz existentes continuam no caminho já chamado. O efeito novo é sair do `atomic` com a exceção e desfazer o segmento. O diff não altera regra de negócio, exportada, cálculo de dinheiro ou `motor_calculo_v2.py`, nem cria juiz. `app/colaboradores/services/vinculo.py:321–335` (anexo), `app/colaboradores/services/vinculo.py:338–351` (cópia), `app/ponto/portas/celula.py:309–313, 417–426, 480–524`.

**3. RELATO contra o aval.** A decisão coincide: escritor único, pouso só da porta de vínculo com opus final novo que aprove depois do aval, e signal na fatia 2 depois do pouso da E4B. **Há omissão literal:** a linha do RELATO deixa de fora `falha nunca muda` e `outbox da E4B ou recusa com motivo, o Code decide lendo o vivo`. As referências ao signal aparecem na descrição anterior, na linha 11. `app/docs/RELATO.md:9–11`, `app/docs/PROMPTS.md:3581`.

**4. Chamadores.** O censo encontrou quatro chamadas diretas no código de aplicação. A mudança vale quando a chamada de regeneração lança uma exceção que antes era capturada e o restante do ato podia devolver sucesso. O ramo inclui `data_inicio == hoje`. `app/colaboradores/services/vinculo.py:323–335, 390` (cópia), `app/colaboradores/services/vinculo.py:324–332` (anexo).

| Chamador direto | O que acontece com a exceção |
|---|---|
| `vincular_escala` | Trata as classes reconhecidas como recusa de negócio e apresenta a mensagem. Relança falha técnica como o `RuntimeError` do anexo, que chega a HTTP 500. `app/colaboradores/views.py:449, 457–472`, `app/core/erros.py:40–55, 71–75`. |
| `trocar_escala_porta` | Propaga para o chat. `_aplicar_troca` trata `ValueError` como `intake_recusado`. `RuntimeError` sobe até HTTP 500 no “sim” do chat. `app/colaboradores/services/troca_pelo_chat.py:64–75`, `app/core/views_ia.py:167–168, 883–893, 1019–1027`. |
| `realocar_vinculo_para_destino` | O `try` cobre só o juiz. A exceção do executor sobe até HTTP 500 nas três entradas: realocação da lista, aplicação de proposta e ação `realocar_regua` no chamado antigo. `app/escala/regua_defesa.py:317–332`, `app/escala/views.py:443–455, 466–475, 505–511`, `app/chamados/views.py:451–454`. |
| `Command._curar`, no `censo_fase_12x36 --curar` | Trata `Exception`, imprime `RECUSADO` com o motivo e segue o laço. É saída de comando. `app/ponto/management/commands/censo_fase_12x36.py:268, 400–402, 425–433`. |

A cópia conserva o `except` antigo. O RELATO registra `b13b9d188` e prevê o opus final novo depois da inteira. A correspondência do anexo com o intervalo Git informado, o `APROVA` pós-aval, a execução dos testes e os efeitos em produção ficam como `[nao verificado]`. `app/colaboradores/services/vinculo.py:323–335`, `app/docs/RELATO.md:427`.

## 06/12 14:05 · sessao e4378fbcffb3 · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: colher os CASOS e comparar as rubricas com apenas a regra isolada na mesma sombra | onde: app/docs/PROMPTS.md:3579  
leis lidas: L-008 `app/docs/LEIS.md:66`, L-085 `app/docs/LEIS.md:117`, L-092 `app/docs/LEIS.md:125`, L-097 `app/docs/LEIS.md:115`, L-099 `app/docs/LEIS.md:122`, L-113 `app/docs/LEIS.md:155`, RAMO2-LEI-A `app/docs/CORTES.md:657`, CINCO `app/docs/PROMPTS.md:3462`, HERANCA-PELO-CINCO `app/docs/PROMPTS.md:3579` e DINHEIRO `.claude/skills/dinheiro-e-exportacao/SKILL.md:15`.

A cópia já contém a decisão da D1. O `RELATO` registra delta de código de produção zero para a D1 e situa o pouso da herança na RAMO2. A lista de PKs e rubricas que mudam **por esta regra** continua `[nao verificado]`. O delta fornecido compara duas árvores inteiras e seu script só imprime totais mensais. A correspondência entre a cópia sem `.git` e o hash informado também fica `[nao verificado]`. `app/docs/RELATO.md:424`, `app/docs/RELATO.md:437`, `app/docs/RELATO.md:21646`, `delta_c4/script.py:40`, `delta_c4/script.py:57`

## Funções reais na cópia

- **Dia da jornada.** `MotorBase.calcular_mes` começa pelo dia do juiz do turno, mede o vão desde a saída do par anterior e decide entre virada de vínculo, cobertura e herança. A atribuição por herança é `data_jornada = _prev_dj`. O dia resolvido segue para `calcular_periodo`, para a guarda L-097 e para o mapa `ResultadoMes.dia_da_jornada`. `_dia_do_turno_do_par` consulta a geometria do turno e fornece o caminho do cálculo avulso. A comparação do motor é `<= 6`, incluindo 360 minutos exatos. O aval pede `< 6` e a borda exata tem ticket próprio. `app/ponto/motor_calculo_v2.py:1039`, `app/ponto/motor_calculo_v2.py:2660`, `app/ponto/motor_calculo_v2.py:2691`, `app/ponto/motor_calculo_v2.py:2741`, `app/ponto/motor_calculo_v2.py:3011`, `app/docs/TICKETS.md:1206`
- **Folga comum e zero HE100-feriado.** O mesmo laço julga a folga em `data_jornada`, via `EscalaColaborador.eh_dia_trabalho` ou pelo fallback `_folga_pelo_dia_previsto`, e registra a resposta em `_folga_do_par`. `_dia_sem_previsto_fora_da_janela` usa **D** para a dispensa de autorização por feriado. Quando incide o bloqueio da folga comum, zera o par e publica a pendência em D. A classificação em dinheiro de `periodos_ft` passa por `particionar_ft` e `rubrica_da_folga`, que leem a jornada publicada e o calendário aplicável. Assim, D comum tem zero HE100-feriado mesmo quando uma autorização permite pagar a folga. O teste integrado exige zero HE100-feriado e duas pendências de 240 min em D no caso sem autorização. `app/ponto/motor_calculo_v2.py:2729`, `app/escala/models.py:1080`, `app/ponto/motor_calculo_v2.py:1620`, `app/ponto/motor_calculo_v2.py:1651`, `app/ponto/motor_calculo_v2.py:1674`, `app/ponto/calculador/regras.py:370`, `app/ponto/calculador/regras.py:398`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1253`

## SCRIPT

A sonda chama o fechamento real em memória, com as janelas de cada empresa e todas as empresas do tenant `juliani`. Observa a atribuição no laço da fatia mensal e conta pares fechados cuja data **muda** pelo ramo do vão `< 6 h`. Uma entrada que já veio atribuída a D pela geometria fica fora desse recorte. A apuração auxiliar de órfãos usa a data civil na soma mensal e fica fora do censo de jornadas publicadas pela fatia. `app/ponto/services/fechamento.py:412`, `app/ponto/services/fechamento.py:829`, `app/ponto/services/fechamento.py:961`, `app/ponto/services/fechamento.py:1035`, `app/ponto/motor_calculo_v2.py:2663`, `app/ponto/motor_calculo_v2.py:2691`

`minutos` soma o `minutos_trabalhados` dos pares herdados imediatamente antes da guarda de dia sem previsto. Assim, uma cauda bloqueada pode aparecer no censo com seus minutos apurados no par. `d_folga=1` exige a folga que o motor registrou em D e D fora do calendário de feriados do próprio motor. `app/ponto/motor_calculo_v2.py:1076`, `app/ponto/motor_calculo_v2.py:1655`, `app/ponto/motor_calculo_v2.py:2741`

Validei em memória a sintaxe e os três pontos observados. A execução na sombra e a saída `CASO` ficam `[nao verificado]`. O Python abaixo é compatível com a entrada do wrapper. O wrapper em si regrava o env do leitor, cria e apaga um temporário e acrescenta trilha, operações incompatíveis com a restrição de arquivos desta leitura. `bin/sonda_leitura.sh:132`, `bin/sonda_leitura.sh:216`, `bin/sonda_leitura.sh:239`, `bin/sonda_leitura.sh:248`

```python
import logging
import sys
from datetime import timedelta
from inspect import getsourcelines
from math import fsum

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from ponto.motor_calculo_v2 import MotorBase, MotorComercial, MotorTurnoPartido
from ponto.services import fechamento

motor_base = MotorBase.calcular_mes
overrides = (
    MotorComercial.calcular_mes.__code__,
    MotorTurnoPartido.calcular_mes.__code__,
)
fatia = fechamento.apurar_por_fatia.__code__
mensal = fechamento.recalcular_fechamento_mes.__code__
inicio_par, atribui_heranca, antes_guarda = 2661, 2691, 2745
um_dia = timedelta(days=1)


def observar_passada(casos):
    def selecionar(frame, evento, _retorno):
        if evento != "call" or frame.f_code is not motor_base.__code__:
            return None
        chamador = frame.f_back
        while chamador is not None and chamador.f_code in overrides:
            chamador = chamador.f_back
        if (chamador is None or chamador.f_code is not fatia
                or chamador.f_back is None or chamador.f_back.f_code is not mensal):
            return None

        herdou = False

        def observar(frame, evento, _retorno):
            nonlocal herdou
            if evento != "line":
                return observar
            if frame.f_lineno == inicio_par:
                herdou = False
            elif frame.f_lineno == atribui_heranca:
                dados = frame.f_locals
                herdou = (dados["data_jornada"] != dados["_prev_dj"]
                          and dados["_gap_h"] < 6 and dados["saida"] is not None)
            elif frame.f_lineno == antes_guarda and herdou:
                dados = frame.f_locals
                motor = dados["self"]
                periodo = dados["periodo"]
                d = dados["_dia_jornada_por_periodo"][id(periodo)]
                entrada = dados["entrada_local"]
                d1 = entrada.date()
                if d1 == d + um_dia and motor.eh_feriado(d1):
                    folga = int(motor._folga_do_par[entrada] and not motor.eh_feriado(d))
                    chave = (dados["colaborador_id"], d, d1)
                    pares = casos.setdefault(chave, {})
                    medida = (folga, periodo.minutos_trabalhados)
                    if pares.setdefault(dados["_par"], medida) != medida:
                        raise RuntimeError("medidas_conflitantes_do_mesmo_par")
            return observar

        return observar

    return selecionar


if (not getattr(settings, "HASNER_SOMBRA", False)
        or connection.schema_name != "juliani"
        or connection.settings_dict["NAME"] != "sombra"
        or connection.settings_dict["HOST"] != "sombra_db"
        or connection.settings_dict["USER"] != "leitor"):
    raise SystemExit("FIM_SONDA status=erro motivo=ambiente_fora_da_sombra_juliani")

fonte, primeira = getsourcelines(motor_base)
ancoras = (
    (inicio_par, "entrada_local = localizar(entrada)"),
    (atribui_heranca, "data_jornada = _prev_dj"),
    (antes_guarda, "self._dia_sem_previsto_fora_da_janela(data_jornada, entrada, periodo)"),
)
linhas = dict(enumerate(fonte, primeira))
if any(linhas.get(numero, "").strip() != texto for numero, texto in ancoras):
    raise SystemExit("FIM_SONDA status=erro motivo=ancoras_do_motor_divergentes")

ano = 2026
saida = []
pares_medidos = 0
escopo = "abertura"
nivel_log = logging.root.manager.disable
trace_anterior = sys.gettrace()

try:
    logging.disable(logging.CRITICAL)
    with transaction.atomic(durable=True):
        try:
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            agora = timezone.now()
            empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
            for mes in (10, 11):
                for empresa_id in empresas:
                    escopo = f"comp={mes:02d}/{ano} empresa_id={empresa_id}"
                    casos = {}
                    sys.settrace(observar_passada(casos))
                    try:
                        fechamento.recalcular_fechamento_mes(
                            mes, ano, empresa_id, somente_leitura=True,
                            calcular_devido=True, propagar_falha=True, agora=agora,
                        )
                    finally:
                        sys.settrace(trace_anterior)
                    pares_medidos += 1
                    for (pk, d, d1), pares in sorted(casos.items()):
                        folgas = {folga for folga, _minutos in pares.values()}
                        if len(folgas) != 1:
                            raise RuntimeError("folga_divergente_no_mesmo_dia")
                        minutos = fsum(valor for _folga, valor in pares.values())
                        saida.append(
                            f"CASO {escopo} colaborador_pk={pk} D={d} D1={d1} "
                            f"d_folga={folgas.pop()} minutos={minutos:.3f}"
                        )
        finally:
            transaction.set_rollback(True)
except Exception as erro:
    raise SystemExit(f"FIM_SONDA status=erro {escopo} classe={type(erro).__name__}") from None
finally:
    logging.disable(nivel_log)

for linha in saida:
    print(linha)
print(f"FIM_SONDA status=ok pares_medidos={pares_medidos} casos={len(saida)}")
```

## Rubricas e dono do delta

| Alcance | Rubricas e motivo |
|---|---|
| Pode mover diretamente | `horas_extras_100_feriado`, `horas_extras_100`, `horas_extras`, `horas_extras_100_noturna` e `horas_folga_trabalhada`. A dobra e a folga usam o dia atribuído, com o ramo histórico da FT em outubro. O campo mensal para feriado é `horas_extras_100_feriado`, lido no export como `hora_extra_feriado_diurna`. `app/ponto/calculador/regras.py:398`, `app/ponto/services/fechamento.py:1183`, `app/ponto/services/fechamento.py:1199`, `app/folha/export.py:385`, `app/folha/export.py:437`, `app/folha/export.py:457` |
| Pode mover conforme o par e a semana | `horas_trabalhadas`, `horas_noturnas` e `horas_intra_indenizada` quando a janela bloqueia ou libera minutos. `horas_atraso` e `horas_saida_antecipada` dependem da classificação e dos marcos. HE50, HE50 noturna, banco e DSR podem mudar pela composição diária e semanal. O reflexo exclui a dobra de feriado da base e usa os dias trabalhados da semana. `app/ponto/motor_calculo_v2.py:1655`, `app/ponto/motor_calculo_v2.py:2865`, `app/ponto/motor_calculo_v2.py:2922`, `app/ponto/motor_calculo_v2.py:3624`, `app/ponto/motor_calculo_v2.py:3729`, `app/ponto/motor_calculo_v2.py:3751`, `app/ponto/services/fechamento.py:1211`, `app/ponto/services/fechamento.py:1233` |
| Fora do efeito direto sobre o par fechado | `inconsistencias` vêm das anomalias produzidas antes da herança e do indicador de mês sem movimento. `turnos_abertos` conta períodos abertos descontadas as sobras vinculadas. Uma mudança nesse contador exige investigar quais abertos entraram na apuração ou passaram pelo filtro. `horas_falta` vem do mapa de ausências, e `minutos_previstos`, `dias_previstos`, `dias_incertos`, `minutos_abonados` e `minutos_realizados` vêm da grade da célula. `app/ponto/motor_calculo_v2.py:2607`, `app/ponto/adaptador_motor.py:60`, `app/ponto/services/fechamento.py:847`, `app/ponto/services/fechamento.py:1132`, `app/ponto/services/fechamento.py:1240`, `app/ponto/services/fechamento.py:1287`, `app/ponto/services/fechamento.py:1302`, `app/ponto/services/fechamento.py:1341` |

No anexo, `hoje` é o valor calculado por cada árvore contra o mesmo `gravado` informado. Para uma chave que desaparece do diff, o `hoje` do lado omitido é igual a `gravado` **se o gravado era o mesmo nas duas passadas**. Com essa leitura, seguem as atribuições que o dado permite. `delta_c4/script.py:57`, `delta_c4/script.py:67`

| Comp. | Empresa | PK | Linhas do delta e atribuição |
|---|---:|---:|---|
| 10/2026 | 2 | 297 | `horas_reflexo_dsr` **0,8367 → 0,6529**. O `RELATO` registra os valores exatos no laudo da RAMO2 e a etapa que mediu o efeito da semanal. Dono provável **ESTRUTURA**, RAMO2 semanal. A coincidência de PK e rubrica não atribui as outras linhas desse PK. Hunk `17a55,71` do anexo. `app/docs/RELATO.md:874`, `app/docs/RELATO.md:2812` |
| 11/2026 | 2 | 922 | `horas_reflexo_dsr` **0 → 5,4463**. O mesmo efeito está documentado na medição da RAMO2 semanal. Dono provável **ESTRUTURA**, RAMO2 semanal. A linha de `turnos_abertos` desse PK exige outra evidência. Hunk `1193,1238c1315,1316` do anexo. `app/docs/RELATO.md:2720`, `app/docs/RELATO.md:2812`, `app/ponto/services/fechamento.py:1241` |
| 11/2026 | 3 | 82 | `horas_extras_100_feriado`, `horas_extras_100` e `horas_extras` sobem **7,11 h** cada. O histórico identifica a dobra de 20/11 com esse valor na remoção do filtro de borda do feriado. Dono provável **ESTRUTURA**, item (c) da RAMO2, fora da D1 de folga comum. Hunk `1357,1437c1420,1428` do anexo. `app/docs/RELATO.md:21247`, `app/docs/RELATO.md:21257`, `app/docs/RELATO.md:2281`, `app/docs/PROMPTS.md:3401` |
| 11/2026 | 2 | 215 | `horas_saida_antecipada` **0 → 1,05 h** e `turnos_abertos` **3 → 2**. O histórico liga a saída antecipada de 20/11 e o fechamento do turno à remoção do filtro de borda. Dono provável **ESTRUTURA**, item (c) da RAMO2. Hunk `930,1118c1247,1263` do anexo. `app/docs/RELATO.md:21247`, `app/docs/RELATO.md:21257`, `app/docs/RELATO.md:2281` |
| 11/2026 | 2 | 174 | `horas_extras_100_feriado`, `horas_extras_100` e `horas_extras` caem **7,72 → 6,67 h**. São compatíveis com perda de dobra. O dia, o vão e o nexo com a D1 ficam `[nao verificado]`. Hunk `930,1118c1247,1263` do anexo. `app/ponto/services/fechamento.py:1199`, `delta_c4/script.py:57` |

**Demais linhas de `inconsistencias` e `turnos_abertos`.** As linhas de `inconsistencias` pertencem à apuração de anomalias ou movimento, fora da guarda D1. Para `turnos_abertos`, a **RAZAO-DA-SOBRA** é candidata **ESTRUTURA** quando muda o filtro que publica o aberto. Uma mudança no pareamento ou na atribuição da batida também tem caminho próprio, com **DIA-DA-BATIDA-JUIZ-UNICO** como candidata estrutural. O dono L-099 por PK permanece `[nao verificado]`: o juiz precisa do dia, da batida fora do turno ou ímpar, do vínculo, da folga definida e de Cadastro × Realidade. Esses insumos também podem levar a **BATIDA** ou **CADASTRO**. `delta_c4/delta.txt:3`, `delta_c4/delta.txt:16`, `app/docs/CORTES.md:659`, `app/docs/RELATO.md:143`, `app/ponto/juiz_dia_aberto.py:12`, `app/ponto/management/commands/e6_oraculo.py:98`, `app/ponto/management/commands/e6_oraculo.py:182`

A saída `CASO` dá a população atingida pelo ramo. O PRONTO ainda exige a diferença de rubricas por PK sob os mesmos insumos e relógio, com a mudança isolada. Os números mensais do anexo e as medições históricas identificam as pistas acima. O delta isolado da D1 permanece `[nao verificado]`. `app/docs/PROMPTS.md:3579`, `app/docs/RELATO.md:424`, `delta_c4/script.py:31`, `delta_c4/script.py:57`

## 06/12 13:59 · sessao 5ccf40ef6cb0 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os REDs ORM e os mutantes, depois opus verificar | onde: app/ponto/tests/test_atela_pergunta_sem_par_orm.py:143  
leis lidas: L-061, L-088 e L-126 (`app/docs/LEIS.md:95`, `:120`, `:147`) · RESPOSTA-LEI-A-TELA-2411-0050 item 1 (`app/docs/CORTES.md:649`) · RED-CERTO e avais (`app/docs/PROMPTS.md:3225`, `:3258`, `:3265`).

Apliquei primeiro os dez arquivos da c1, conferidos pelos hashes do anexo. A edição da c2 ficou no teste ORM. O RED 6 agora registra um atestado aprovado com `data`, `data_fim` e `registrado_por`. O teste exige que a célula grave essa ausência e que o dia tenha zero perguntas e zero marco `batida_sem_par`. (`app/ponto/models.py:666`, `:706`, `:753`, `:814` · `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:180`)

| Mutante | Asserção que detecta a remoção |
|---|---|
| `M_sem_append` — trocar `out.append(FURO_PARCIAL_SEM_PAR[ponta_sem_par])` por `pass`. (`app/ponto/supra_juiz.py:485`) | `test_red3_entrada_sem_saida_e_saida_orfa_lavram_furo_parcial` esperava `batida sem par: falta saída` e recebeu `None`. Falha observada com o mutante em memória e com o classificador da base. Os cinco testes sem ORM passaram com a cura. (`app/ponto/tests/test_atela_pergunta_sem_par.py:30`) |
| `M_sem_repasse` — trocar `self._repassar_sem_par(colab, chamado)` por `pass`. (`app/ponto/management/commands/detectar_ausencias.py:783`) | `test_red5_o_detector_repassa_ao_chamado_do_dia_que_renasce` exige `[(chamado.pk, 'orfao_14h')]` na saída do detector real. A expectativa é receber `[]` com o mutante, antes que a releitura do cartório possa repassar. O controle anterior segue exigindo uma única pergunta e que o chamado regularizado permaneça resolvido. ORM [nao verificado]. (`app/ponto/tests/test_atela_pergunta_sem_par_orm.py:119`, `:143`, `:152` · `app/ponto/services/cartorio.py:1132`, `:2044`) |

A execução ORM ficou pendente pela restrição de acesso ao banco. O Python disponível também falhou ao importar `django.test`. (`app/config/settings/ci.py:6` · `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:5`)

**Arquivos tocados**

- Cura c1 · `app/chamados/juizes.py:567`, `app/chamados/services/disputa_emissao.py:1108`, `app/escala/orfa_classe.py:48`, `app/escala/services/leitor_celula.py:506`, `app/ponto/management/commands/detectar_ausencias.py:783`, `app/ponto/services/cartorio.py:1590`, `app/ponto/services/lastro.py:62`, `app/ponto/supra_juiz.py:485`.
- Testes · `app/ponto/tests/test_atela_pergunta_sem_par.py:30` da c1 e `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:119` com os ajustes da c2.

**Quem lê e quem escreve.** A grade e os juízes de lastro leem a ata. Calendário e gaveta da A-TELA, App, fio do painel e prévia da folha consomem a pergunta gravada. A prévia da folha exige lâmpada apagada com hora para gerar a linha. (`app/escala/services/leitor_celula.py:506` · `app/ponto/services/lastro.py:179` · `app/colaboradores/services/calendario.py:596` · `app/colaboradores/services/drawer.py:110` · `app/chamados/services/pergunta_no_app.py:45` · `app/chamados/services/fio.py:322` · `app/folha/previa.py:64`, `:84`)

**Single Writer Principle.** A lavra grava `batida_sem_par`, o emissor espelha o marco no chamado e o repasse usa `PerguntaDisputa.abrir` para nascer a pergunta datada. (`app/docs/GLOSSARIO.md:12` · `app/ponto/services/cartorio.py:1590`, `:2044` · `app/chamados/services/disputa_emissao.py:1204` · `app/chamados/models.py:3273`)

## 06/12 13:46 · sessao 06e1a8d7ce43 · REMEDE-R1-0612 · leitura · origem=Code

RESUMO: achado 54 | proximo: registrar a remedição e o achado do placar no RELATO | onde: app/docs/RELATO.md:1244  
leis lidas: LEI-AKITA 2, 8 e 9 (`CLAUDE.md:14–16,29–32`), L-002, L-032, L-084, L-085, L-099 e L-114 (`app/docs/LEIS.md:60,80,116–117,122,154`).

## A. 24/11 × 04/12 × 06/12 por dono

A ordem das parcelas é **ESTRUTURA + CADASTRO + BATIDA = TOTAL**, em dias-colab. O método do aval usa a tabela e o CSV do mesmo julgamento por competência. `aval_remede_r1_0612_1320.txt:1`, `app/docs/PROMPTS.md:2874`, `app/core/placar_estrutural.py:133`.

| Comp. | 24/11 | 04/12 | 06/12 |
|---|---|---|---|
| 10/2026 | **26 + 75 + 217 = 318** · `app/docs/BACKLOG.md:835` | **28 + 71 + 209 = 308** · `r1_dono_20261204.txt:4–9` | [nao verificado] |
| 11/2026 | **37 + 79 + 275 = 391** · `app/docs/BACKLOG.md:835` | **37 + 73 + 245 = 355** · `r1_dono_20261204.txt:40–45` | **37 + 73 + 245 = 355** · `c11_s.r:14–19` |
| 12/2026 parcial | [nao verificado] | [nao verificado] | **17 + 36 + 97 = 150** · `c12_s.r:16–21` |

**Falta zero nas cinco contas disponíveis.** Em 06/12, `AUTORIDADE SOMA` e `CSV_POR_DONO` batem com a soma das classes de `AUTORIDADE`: comp. 11, `21 + 270 + 41 + 23 = 355`, também `7.795 − 7.440 = 355`; comp. 12, `20 + 106 + 12 + 12 = 150`, também `3.691 − 3.541 = 150`. `app/docs/BACKLOG.md:835`, `r1_dono_20261204.txt:4–9,40–45`, `c11_s.r:9–19`, `c12_s.r:11–21`, `app/ponto/management/commands/e6_oraculo.py:425–439`.

A comp. 12 é parcial. No corte 21, a janela nominal é de 21/11 a 20/12 e a comparação em 06/12 vai até 06/12 inclusive. As 14 datas futuras dessa janela ficam fora das divergências. O corte efetivo por empresa e o carimbo da sombra fora dos anexos ficam [nao verificado]. `confere_r.md:12`, `app/ponto/janelas.py:22–33,48–69`, `app/ponto/management/commands/e6_oraculo.py:315–338`, `app/ponto/services/espelho.py:1272–1279,1300–1305`.

## B. Dias ESTRUTURA por obra dona

O E6 calcula `dif = piso − espelho`, aplica a tolerância de 10 min e classifica pelos zeros ou pelo limite de 60 min antes do arredondamento. O juiz do R1 preenche `dono_da_divergencia` separadamente. `CORTE_do_oraculo` vem do corte marcado pelo núcleo, e `/faixa` e `/FORA` vêm da posição do espelho no intervalo piso–teto, com tolerância de 10 min. A obra dona é atribuída pelo escopo registrado no bloco OBRAS. `app/ponto/management/commands/e6_oraculo.py:98–110,182–195,359–404,445–451`, `app/ponto/calculador/nucleo.py:219–228`, `app/docs/BACKLOG.md:717,2843`, `app/docs/LEIS.md:122`.

### ORACULO-E6-43-DEFEITOS, via EV-NA-BRECHA-1611 — comp. 11: 9 · comp. 12: 9

Os três `CORTE_do_oraculo` entram pelo carimbo do núcleo. Para col252, usei o escopo de pausa curta pelo padrão recorrente das linhas, com quatro batidas, `diverge_10_60` e diferença de +45 a +48 min. A causa de cada dia novo de col252 fica [nao verificado]. `app/docs/BACKLOG.md:827`, `app/docs/GRADE-MESTRA.md:303`, `app/docs/RELATO.md:1244,6323`, `app/ponto/management/commands/e6_oraculo.py:395–403`, `c11_s.r:34–40,51,54`, `c12_s.r:27–35`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:34` | `ESTRUTURA 2\|252\|2026-11-09\|ESTRUTURA\|551\|597\|610\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:35` | `ESTRUTURA 2\|252\|2026-11-10\|ESTRUTURA\|551\|598\|611\|47\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:36` | `ESTRUTURA 2\|252\|2026-11-11\|ESTRUTURA\|550\|598\|611\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:37` | `ESTRUTURA 2\|252\|2026-11-13\|ESTRUTURA\|551\|597\|611\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:38` | `ESTRUTURA 2\|252\|2026-11-17\|ESTRUTURA\|553\|598\|612\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:39` | `ESTRUTURA 2\|252\|2026-11-18\|ESTRUTURA\|550\|596\|610\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:40` | `ESTRUTURA 2\|252\|2026-11-19\|ESTRUTURA\|554\|599\|613\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:51` | `ESTRUTURA 3\|909\|2026-11-11\|ESTRUTURA\|831\|245\|374\|-586\|diverge_acima_60/FORA\|IMPAR\|CORTE_do_oraculo\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:54` | `ESTRUTURA 2\|922\|2026-11-02\|ESTRUTURA\|419\|282\|479\|-137\|diverge_acima_60/faixa\|IMPAR\|CORTE_do_oraculo\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:27` | `ESTRUTURA 2\|218\|2026-12-01\|ESTRUTURA\|421\|381\|632\|-40\|diverge_10_60/faixa\|IMPAR\|CORTE_do_oraculo\|trabalhou \|n_batidas=6` |
| 12 | `c12_s.r:28` | `ESTRUTURA 2\|252\|2026-11-23\|ESTRUTURA\|552\|599\|612\|47\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:29` | `ESTRUTURA 2\|252\|2026-11-24\|ESTRUTURA\|550\|596\|610\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:30` | `ESTRUTURA 2\|252\|2026-11-25\|ESTRUTURA\|549\|594\|609\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:31` | `ESTRUTURA 2\|252\|2026-11-26\|ESTRUTURA\|551\|598\|612\|47\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:32` | `ESTRUTURA 2\|252\|2026-11-27\|ESTRUTURA\|550\|595\|610\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:33` | `ESTRUTURA 2\|252\|2026-12-01\|ESTRUTURA\|553\|601\|614\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:34` | `ESTRUTURA 2\|252\|2026-12-03\|ESTRUTURA\|554\|599\|614\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:35` | `ESTRUTURA 2\|252\|2026-12-04\|ESTRUTURA\|552\|598\|611\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |

### EV-NA-BRECHA-1611 — comp. 11: 2 · comp. 12: 0

O complemento da obra registra col114 de 08/11 e col884 de 08/11 pelos papéis das batidas internas e pela origem dos descontos de pausa. `app/docs/BACKLOG.md:827`, `r1_dono_20261204.txt:51,74`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:27` | `ESTRUTURA 3\|114\|2026-11-08\|ESTRUTURA\|439\|429\|499\|-10\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:50` | `ESTRUTURA 2\|884\|2026-11-08\|ESTRUTURA\|679\|699\|739\|20\|diverge_10_60\|par\|4\|rejeitado \|n_batidas=4` |

### MOTOR-LE-O-TURNO — comp. 11: 11 · comp. 12: 0

São as dez chaves da primeira atribuição de 04/12 mais col302 de 20/11, registrada como R66 no complemento. As onze têm classe `e6_zero_esp_trabalho`. `app/docs/BACKLOG.md:2470`, `app/docs/RELATO.md:1244,1279`, `r1_dono_20261204.txt:66`, `app/ponto/management/commands/e6_oraculo.py:370–372`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:22` | `ESTRUTURA 4\|37\|2026-11-14\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:25` | `ESTRUTURA 3\|113\|2026-10-30\|ESTRUTURA\|242\|0\|0\|-242\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:26` | `ESTRUTURA 3\|113\|2026-11-01\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:30` | `ESTRUTURA 2\|200\|2026-10-29\|ESTRUTURA\|180\|0\|0\|-180\|e6_zero_esp_trabalho\|par\|3\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:31` | `ESTRUTURA 2\|200\|2026-11-02\|ESTRUTURA\|180\|0\|0\|-180\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:41` | `ESTRUTURA 2\|296\|2026-11-02\|ESTRUTURA\|345\|0\|0\|-345\|e6_zero_esp_trabalho\|par\|0\|trabalhou \|n_batidas=0` |
| 11 | `c11_s.r:42` | `ESTRUTURA 2\|302\|2026-11-20\|ESTRUTURA\|296\|0\|0\|-296\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:44` | `ESTRUTURA 2\|382\|2026-11-10\|ESTRUTURA\|418\|0\|0\|-418\|e6_zero_esp_trabalho\|par\|3\|trabalhou \|n_batidas=0` |
| 11 | `c11_s.r:46` | `ESTRUTURA 2\|516\|2026-10-23\|ESTRUTURA\|361\|0\|0\|-361\|e6_zero_esp_trabalho\|par\|2\|folga \|n_batidas=0` |
| 11 | `c11_s.r:47` | `ESTRUTURA 2\|727\|2026-11-10\|ESTRUTURA\|307\|0\|0\|-307\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:48` | `ESTRUTURA 2\|841\|2026-11-16\|ESTRUTURA\|178\|0\|0\|-178\|e6_zero_esp_trabalho\|par\|2\|folga \|n_batidas=0` |

### MOTOR-LE-O-TURNO-DIA-DO-PAR — comp. 11: 2 · comp. 12: 0

O complemento registra R56 e R69, as duas chaves de oito batidas, pelo pertencimento dos pares de madrugada. `app/docs/BACKLOG.md:2097`, `r1_dono_20261204.txt:56,69`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:32` | `ESTRUTURA 2\|200\|2026-11-03\|ESTRUTURA\|420\|598\|720\|178\|diverge_acima_60\|par\|5\|trabalhou \|n_batidas=8` |
| 11 | `c11_s.r:45` | `ESTRUTURA 2\|382\|2026-11-11\|ESTRUTURA\|437\|854\|949\|417\|diverge_acima_60\|par\|5\|trabalhou \|n_batidas=8` |

### O54 · ESPELHO-VERDADE — comp. 11: 4 · comp. 12: 0

O complemento registra R67, R77 e R79 em **E3-geometria**, e R80 em **E1-sem-previsão**. `app/docs/BACKLOG.md:1505`, `r1_dono_20261204.txt:67,77,79–80`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:43` | `ESTRUTURA 2\|334\|2026-11-17\|ESTRUTURA\|300\|682\|805\|382\|diverge_acima_60\|par\|4\|em_aberto \|n_batidas=4` |
| 11 | `c11_s.r:53` | `ESTRUTURA 2\|922\|2026-11-01\|ESTRUTURA\|1382\|68\|68\|-1314\|diverge_acima_60\|par\|4\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:55` | `ESTRUTURA 2\|935\|2026-11-18\|ESTRUTURA\|720\|160\|160\|-560\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:56` | `ESTRUTURA 3\|996\|2026-10-28\|ESTRUTURA\|0\|580\|580\|580\|esp_zero_e6_trabalho\|par\|1\|folga \|n_batidas=2` |

### R1-NOTURNO-DOIS-CASOS — comp. 11: 2 · comp. 12: 0

O BACKLOG registra os dois casos. As duas linhas de 06/12 trazem `ESTRUTURA` no campo do R1. `app/docs/BACKLOG.md:2278`, `app/docs/RELATO.md:1244`, `c11_s.r:52,58`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:52` | `ESTRUTURA 2\|922\|2026-10-29\|ESTRUTURA\|577\|402\|478\|-175\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:58` | `ESTRUTURA 2\|1010\|2026-11-05\|ESTRUTURA\|982\|687\|747\|-295\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=4` |

### SEM DONO — comp. 11: 7 · comp. 12: 8

Obra dona por chave [nao verificado]. Na comp. 11, col112 tem candidatura registrada para pareamento posicional. Para os outros cinco dias deste grupo na comp. 11, o RELATO aponta mecanismo no oráculo e deixa a equivalência com `ORACULO-E6-43-DEFEITOS` a conferir. O RELATO posterior registra 65/65 atribuídos em 04/12, mas as atribuições nominais desses sete dias ficam [nao verificado] no material fornecido. `app/docs/BACKLOG.md:827,839`, `app/docs/RELATO.md:1279,3170`, `c12_s.r:24–26,36–40`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:23` | `ESTRUTURA 3\|112\|2026-10-21\|ESTRUTURA\|546\|838\|838\|292\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:24` | `ESTRUTURA 3\|112\|2026-10-22\|ESTRUTURA\|541\|835\|835\|294\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:28` | `ESTRUTURA 3\|114\|2026-11-15\|ESTRUTURA\|499\|440\|499\|-59\|diverge_10_60\|par\|4\|feriado \|n_batidas=4` |
| 11 | `c11_s.r:29` | `ESTRUTURA 3\|130\|2026-10-29\|ESTRUTURA\|335\|672\|730\|337\|diverge_acima_60\|par\|1\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:33` | `ESTRUTURA 2\|220\|2026-11-10\|ESTRUTURA\|337\|430\|486\|93\|diverge_acima_60\|par\|1\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:49` | `ESTRUTURA 2\|874\|2026-10-22\|ESTRUTURA\|667\|383\|383\|-284\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:57` | `ESTRUTURA 3\|996\|2026-11-10\|ESTRUTURA\|443\|1026\|1116\|583\|diverge_acima_60\|par\|5\|em_aberto \|n_batidas=6` |
| 12 | `c12_s.r:24` | `ESTRUTURA 2\|202\|2026-11-26\|ESTRUTURA\|481\|529\|541\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:25` | `ESTRUTURA 2\|218\|2026-11-21\|ESTRUTURA\|98\|0\|0\|-98\|e6_zero_esp_trabalho\|par\|3\|em_aberto \|n_batidas=0` |
| 12 | `c12_s.r:26` | `ESTRUTURA 2\|218\|2026-11-30\|ESTRUTURA\|91\|0\|0\|-91\|e6_zero_esp_trabalho\|par\|3\|em_aberto \|n_batidas=0` |
| 12 | `c12_s.r:36` | `ESTRUTURA 2\|272\|2026-12-03\|ESTRUTURA\|252\|0\|0\|-252\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 12 | `c12_s.r:37` | `ESTRUTURA 2\|348\|2026-11-21\|ESTRUTURA\|750\|694\|694\|-56\|diverge_10_60\|par\|2\|folga \|n_batidas=2` |
| 12 | `c12_s.r:38` | `ESTRUTURA 2\|516\|2026-11-29\|ESTRUTURA\|667\|245\|245\|-422\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 12 | `c12_s.r:39` | `ESTRUTURA 2\|601\|2026-11-22\|ESTRUTURA\|576\|0\|0\|-576\|e6_zero_esp_trabalho\|par\|0\|trabalhou \|n_batidas=0` |
| 12 | `c12_s.r:40` | `ESTRUTURA 4\|857\|2026-11-28\|ESTRUTURA\|303\|0\|0\|-303\|e6_zero_esp_trabalho\|par\|1\|trabalhou \|n_batidas=0` |

**Conferência dos grupos, na ordem das tabelas.** Comp. 11: `9 + 2 + 11 + 2 + 4 + 2 + 7 = 37`. Comp. 12: `9 + 0 + 0 + 0 + 0 + 0 + 8 = 17`. **Total: `37 + 17 = 54`**, uma vez por linha `ESTRUTURA` dos anexos. `c11_s.r:14,22–58`, `c12_s.r:16,24–40`.

**Entradas e saídas desde 04/12.** Na comp. 11, pela chave empresa + colab + dia, **37 ficaram, 0 saíram e 0 entraram**. As **17** linhas da comp. 12 são entradas na lista fornecida de 06/12. Entradas e saídas da própria comp. 12 desde 04/12 ficam [nao verificado], pois a rodada anterior cobre as comps. 10 e 11. Os 28 dias da comp. 10 ficam fora da comparação de chaves. `r1_dono_20261204.txt:2,10–38,46–82`, `c11_s.r:22–58`, `c12_s.r:24–40`, `aval_remede_r1_0612_1320.txt:1`.

## C. Achado do placar

**06/12 — ACHADO REMEDE-R1-0612.** O campo `numero de hoje` do R1 ainda cita a remedição de 24/11 e a prova correspondente, de 12 dias antes. Para `medido em`, o gerador extrai a maior data dos nomes que casam com `logs/r1remede/r1_dono_*.txt`. O RELATO registra `r1_dono_20261204.txt` nessa fonte. Com essa data, o veredito em 06/12 dá `VERDE (termometro em dia)` porque passaram dois dias e o limite é de sete. A saída efetivamente publicada em 06/12 fica [nao verificado]. `app/core/placar_estrutural.py:64,126,133–135,653–655,660–671,682–697`, `bin/gerar_estado.py:32–58,79–85,106–121,419–422`, `app/docs/RELATO.md:1244`.

## 06/12 13:42 · sessao 7195935bfb2e · REMEDE-R1-0612 · sonda · origem=Code

RESUMO: achado | proximo: registrar os 17 dia-colab ESTRUTURA da fila 1 | onde: app/ponto/management/commands/e6_oraculo.py:430  
leis lidas: LEI-AKITA 8 (CLAUDE.md:29), L-099 (app/docs/LEIS.md:122), L-114 (app/docs/LEIS.md:154)

O único `rc_sombra` no dado fornecido é `0`. O código do envelope devolve o status da execução. [bin/sonda_leitura.sh:241] [bin/sonda_leitura.sh:251]

A transcrição abaixo é do dado raspado fornecido para a competência 12/2026 e a sombra de 06/12 às 06:04. O envelope mostra como o cabeçalho é emitido e o oráculo mostra como os totais por dono são calculados. A confirmação independente do carimbo, do hash da cópia, do hash de `script.py` e de eventuais linhas fora do recorte fica [nao verificado]. [bin/sonda_leitura.sh:219] [bin/sonda_leitura.sh:221] [app/ponto/management/commands/e6_oraculo.py:427]

```text
sonda_leitura: script.py [4cd42fa5b9168435] no cpuset 4-7, lendo sombra como leitor (LEITURA)

AUTORIDADE {'dia_sem_lavratura_no_espelho': 3892, 'dias_comparados': 3691, 'bate_ate_10min': 3541, 'esp_desconta_janela_declarada': 140, 'dia_batida_impar': 243, 'diverge_acima_60': 106, 'dono_BATIDA': 97, 'impar_que_DIVERGE': 111, 'impar_no_conjunto_do_dia': 110, 'impar_dentro_da_faixa': 100, 'dia_sem_linha_no_espelho': 7182, 'dia_isento_ou_ausencia': 355, 'impar_que_BATE': 132, 'dia_sem_trabalho_ambos': 130, 'diverge_10_60': 20, 'dono_ESTRUTURA': 17, 'e6_zero_esp_trabalho': 12, 'impar_SO_POR_CORTE_do_oraculo': 1, 'dono_CADASTRO': 36, 'impar_FORA_da_faixa': 11, 'esp_zero_e6_trabalho': 12}
AUTORIDADE erros no espelho: 0
AUTORIDADE BATE (ate 10 min): 95.9% de 3691 dias comparados
AUTORIDADE dos que divergem: 100 dentro da faixa piso..teto (indecidivel sem DNA), 11 FORA da faixa (contraditorio)
AUTORIDADE paridade de quem: 110 com contagem impar no conjunto do dia (falta OU sobra batida), 1 partidos SO pelo corte do proprio oraculo
AUTORIDADE ESTRUTURA    17 dia-colab      37.6 h    8 colabs   o sistema se contradiz ou calcula errado DADO o cadastro -- fila 1
AUTORIDADE CADASTRO     36 dia-colab     151.5 h   26 colabs   o DNA nao descreve as batidas -- lista do admin, nao codigo
AUTORIDADE BATIDA       97 dia-colab     523.7 h   65 colabs   falta ou sobra batida -- lista do admin, nao codigo
AUTORIDADE SOMA        150   <- tem de ser igual a soma das classes (150)
AUTORIDADE colabs com divergencia: 92
CSV_POR_DONO {'BATIDA': 97, 'ESTRUTURA': 17, 'CADASTRO': 36} TOTAL 150
CSV_PARIDADE {('IMPAR', 'BATIDA'): 83, ('par', 'ESTRUTURA'): 16, ('IMPAR', 'ESTRUTURA'): 1, ('IMPAR', 'CADASTRO'): 27, ('par', 'CADASTRO'): 9, ('par', 'BATIDA'): 14}
CAB emp|colab|dia|dono_da_divergencia|esp_min|piso_min|teto_min|dif|classe|paridade|dono_da_paridade|veredito
ESTRUTURA 2|202|2026-11-26|ESTRUTURA|481|529|541|48|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|218|2026-11-21|ESTRUTURA|98|0|0|-98|e6_zero_esp_trabalho|par|3|em_aberto |n_batidas=0
ESTRUTURA 2|218|2026-11-30|ESTRUTURA|91|0|0|-91|e6_zero_esp_trabalho|par|3|em_aberto |n_batidas=0
ESTRUTURA 2|218|2026-12-01|ESTRUTURA|421|381|632|-40|diverge_10_60/faixa|IMPAR|CORTE_do_oraculo|trabalhou |n_batidas=6
ESTRUTURA 2|252|2026-11-23|ESTRUTURA|552|599|612|47|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-24|ESTRUTURA|550|596|610|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-25|ESTRUTURA|549|594|609|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-26|ESTRUTURA|551|598|612|47|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-27|ESTRUTURA|550|595|610|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-12-01|ESTRUTURA|553|601|614|48|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-12-03|ESTRUTURA|554|599|614|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-12-04|ESTRUTURA|552|598|611|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|272|2026-12-03|ESTRUTURA|252|0|0|-252|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|348|2026-11-21|ESTRUTURA|750|694|694|-56|diverge_10_60|par|2|folga |n_batidas=2
ESTRUTURA 2|516|2026-11-29|ESTRUTURA|667|245|245|-422|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 2|601|2026-11-22|ESTRUTURA|576|0|0|-576|e6_zero_esp_trabalho|par|0|trabalhou |n_batidas=0
ESTRUTURA 4|857|2026-11-28|ESTRUTURA|303|0|0|-303|e6_zero_esp_trabalho|par|1|trabalhou |n_batidas=0
FIM_LISTA
E6_COLABS_DIVERGENTES 92
FIM_SONDA
rc_sombra=0
```

## 06/12 13:39 · sessao ecec569ad46a · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

**Bloqueia 1 — falta rodar P1 na pista.** Corrigi a âncora de `regenerar_perde_o_dia` no teste. O mutante continua trocando `hoje=hoje` por `hoje=timezone.localdate()` na chamada final da regeneração. A quebra de linha fixa a indentação e evita que o padrão também case com a chamada interna do outbox. [Âncora corrigida](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/colaboradores/tests/test_feriado_matriz_p1.py:61) · [Chamada do outbox](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/ponto/portas/celula.py:402) · [Chamada final](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/ponto/portas/celula.py:448) [nao verificado]

- **Antes**, reproduzi em memória o `RuntimeError` do anexo. A âncora casava duas vezes e o executor exigia uma. **Depois**, os dois testes R6 passaram em memória, com dublês de CLI, relógio e persistência. Na regeneração real, o mutante fez D+1 entrar em `despachados` e acionou a asserção `MORDE:`. [Evidência no relatório](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/r.md:12) [nao verificado]
- **Execução normal.** O isolado e o módulo inteiro pararam no mesmo erro de importação, `_FailedTest.test_feriado_matriz_p1`, por falta de `django.core`. A busca textual e por AST encontrou zero módulos vizinhos que importam `_mutante`. [Resultados](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/r.md:14)
- **Histórico.** O literal do anexo corresponde à chamada final da regeneração na cópia. A linha exata em `8274f718e^` segue [nao verificado]. [Registro](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/r.md:6)

## 06/12 13:39 · sessao 195161b68a94 · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: comprovar a lista de PKs e rubricas com o delta do motor na mesma sombra | onde: app/docs/PROMPTS.md:3579  
leis lidas: L-085 (`app/docs/LEIS.md:117`), L-092 (`app/docs/LEIS.md:125`), L-097 (`app/docs/LEIS.md:115`), L-099 (`app/docs/LEIS.md:122`), L-113 (`app/docs/LEIS.md:155`), RAMO2-LEI-A (`app/docs/CORTES.md:657`), CINCO (`app/docs/PROMPTS.md:3462`), HERANCA-PELO-CINCO (`app/docs/PROMPTS.md:3579`), DINHEIRO (`.claude/skills/dinheiro-e-exportacao/SKILL.md:15`).

### 1. Onde mora a cura

**A herança já está no código da cópia.** O `RELATO` registra o pouso da `RAMO2-HERANCA-VAO` na `main` pelo merge `54f9b267e`, em 04/12 às 20:25. A cópia de pouso registrada é `/home/ronald/wt-pouso-ramo2-193120`, commit `a2df72fdf`. Para a `FERIADO-L097-HERANCA-D1`, o resumo do `resto_c1` registra **delta de produção zero, com prova e frota pendentes naquela etapa**. A cópia não contém `.git` nem os arquivos de `dossie_c1` e `resto_c1`. A ancestralidade do hash informado e uma wt ou commit separado da D1 ficam [nao verificado]. `app/docs/RELATO.md:9` `app/docs/RELATO.md:415` `app/docs/RELATO.md:417` `app/docs/RELATO.md:21494` `app/docs/RELATO.md:21535`

No motor, `calcular_mes` resolve `data_jornada` pela herança e pelas exceções de cobertura e virada de vínculo. Usa esse dia para julgar a folga do par, calcular o período e aplicar a guarda da L-097. A partição da folga também lê o dia publicado antes de classificar a rubrica. O teste da D1 fixa o caso de vão de 5 h, D de folga comum, D+1 feriado e zero HE100-feriado sem autorização. `app/ponto/motor_calculo_v2.py:2660` `app/ponto/motor_calculo_v2.py:2729` `app/ponto/motor_calculo_v2.py:1643` `app/ponto/calculador/regras.py:398` `app/ponto/tests/test_feriado_um_juiz_porta.py:1253`

As **1.552 linhas** são `FechamentoMensal` gravado × motor carregado na rodada. O cabeçalho identifica o hash do **script**, e o wrapper usa a árvore padrão ou o override `SONDA_ARVORE`. O hash do motor executado fica [nao verificado]. Se a rodada usou a `main` documentada no `RELATO`, ela já incluía a herança. Em qualquer caso, o anexo contém uma única execução e o delta antes × depois da cura fica [nao verificado]. `s.out:1` `s.out:1747` `script.py:40` `script.py:51` `bin/sonda_leitura.sh:216` `bin/sonda_leitura.sh:232` `app/docs/RELATO.md:21535`

### 2. Linhas por causa e dono

**HERANCA — nenhum PK confirmado pelo anexo.** A sonda imprime totais mensais. Para casar qualquer um dos dois predicados, faltam o dia D, sua classe, o feriado de D ou D+1, o par e seu dia atribuído e, para a cauda, o vão desde a saída anterior. O dono L-099 também depende de insumos do dia, como vínculo, folga definida, batidas e Cadastro × Realidade. A classificação nominal fica [nao verificado]. `script.py:57` `script.py:70` `app/docs/PROMPTS.md:3579` `app/ponto/management/commands/e6_oraculo.py:98` `app/ponto/management/commands/e6_oraculo.py:113`

**Outra causa ou causa em aberto — triagem das diferenças numéricas de HE100-feriado.** São 15 PKs em outubro. Cada célula abaixo mostra `gravado → hoje`. O código pode mover as três rubricas juntas ao somar a dobra de uma folga em feriado. Há registro no código do PK **784** como folga em feriado trabalhado com 5,03 h. A causa de cada diferença mensal desta rodada fica [nao verificado]. `app/ponto/services/fechamento.py:1184` `app/ponto/services/fechamento.py:1195` `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:13` `s.out:578`

| Comp. | Empresa | PK | `horas_extras_100_feriado` | `horas_extras` | `horas_extras_100` | Fonte |
|---|---:|---:|---:|---:|---:|---|
| 10/2026 | 2 | 191 | 8.00 → 7.0 | 8.00 → 7.0 | 8.00 → 7.0 | `s.out:30–32` |
| 10/2026 | 2 | 203 | 0.00 → 7.08 | 0.00 → 7.08 | 0.00 → 7.08 | `s.out:43–45` |
| 10/2026 | 2 | 242 | 0.00 → 6.85 | 0.00 → 6.85 | 0.00 → 6.85 | `s.out:65–67` |
| 10/2026 | 2 | 263 | 7.00 → 6.0 | 11.37 → 10.37 | 7.37 → 6.37 | `s.out:76–78` |
| 10/2026 | 2 | 309 | 0.00 → 7.16 | 0.00 → 7.16 | 0.00 → 7.16 | `s.out:101–103` |
| 10/2026 | 2 | 382 | 7.18 → 6.99 | 7.53 → 7.34 | 7.18 → 6.99 | `s.out:141–144` |
| 10/2026 | 2 | 476 | 0.00 → 7.4 | 0.00 → 7.4 | 0.00 → 7.4 | `s.out:326–328` |
| 10/2026 | 2 | 617 | 0.00 → 7.01 | 0.00 → 7.01 | 0.00 → 7.01 | `s.out:455–457` |
| 10/2026 | 2 | 784 | 0.00 → 5.03 | 0.00 → 5.03 | 0.00 → 5.03 | `s.out:578–580` |
| 10/2026 | 2 | 864 | 0.00 → 7.48 | 0.00 → 7.48 | 0.00 → 7.48 | `s.out:680–683` |
| 10/2026 | 2 | 941 | 7.64 → 6.64 | 7.64 → 6.64 | 7.64 → 6.64 | `s.out:909–911` |
| 10/2026 | 2 | 944 | 0.00 → 7.04 | 0.00 → 7.04 | 0.00 → 7.04 | `s.out:912–914` |
| 10/2026 | 2 | 951 | 0.00 → 7.35 | 0.00 → 7.35 | 0.00 → 7.35 | `s.out:921–923` |
| 10/2026 | 3 | 82 | 7.88 → 6.71 | 9.38 → 8.21 | 7.88 → 6.71 | `s.out:1121–1123` |
| 10/2026 | 3 | 87 | 6.24 → 6.04 | 6.24 → 6.04 | 6.24 → 6.04 | `s.out:1128–1130` |

**ESTRUTURA — diferença observável de universo.** São 47 combinações de empresa, PK e competência com um lado `AUSENTE`, gerando 24 linhas cada, **1.128 ao todo**. A sonda emite todas as rubricas quando falta o registro de um lado, inclusive HE100-feriado `0.00 → AUSENTE` e `AUSENTE → 0.0`. O motivo da entrada ou saída de cada PK e seu dono formal L-099 ficam [nao verificado]. Em novembro, as 40 diferenças entre dois valores presentes são de `turnos_abertos`. `script.py:57–73` `s.out:104–127` `s.out:942–965` `s.out:1371–1543` `s.out:1568–1650` `s.out:1675–1722` `app/ponto/management/commands/e6_oraculo.py:98–110`

### 3. `exportada=0` em 10/2026

**É o resultado esperado, sem evidência de furo da sonda.** A flag imprime `competencia_entregue(empresa_id, mes, ano)`. O juiz procura o `ExportacaoDominio` vigente e não invalidado dessa tripla. O corte GUARDA-10-B registra outubro como pago à mão, sem TXT, e retirou `(10, 2026)` da `GUARDA_COMPETENCIA`. A guarda de recálculo exige **entrada na guarda e exportação vigente**. A flag por si só é informativa e a sonda continua em leitura. O estado atual de produção fica [nao verificado]. `s.out:3–1322` `script.py:34–53` `app/folha/export.py:661–699` `app/folha/models.py:192–225` `app/ponto/services/fechamento.py:38–52` `app/ponto/services/fechamento.py:1826–1838` `app/docs/PROMPTS.md:2967`

### 4. Comando para medir na sombra existente

A interface da casa é `SONDA_ARVORE="$CURA_APP" bin/sonda_leitura.sh --sombra "$SONDA"`. O wrapper regrava o env do leitor, cria uma cópia temporária, reafirma grants e acrescenta uma linha à trilha. Com a restrição de escrita, a invocação abaixo usa a credencial e a rede **já provisionadas**, monta o código somente para leitura e passa o mesmo `script.py` por stdin. A execução e a disponibilidade dessas precondições ficam [nao verificado]. `bin/sonda_leitura.sh:93–104` `bin/sonda_leitura.sh:115–164` `bin/sonda_leitura.sh:216–250` `app/config/settings/sombra.py:29–60` `app/config/settings/saas.py:119–166` `script.py:22–29`

```bash
SONDA="$PWD/logs/FERIADO-L097-HERANCA-D1/sonda_frota_c1/script.py"

medir() {
  docker run --rm -i --pull=never --read-only --log-driver=none \
    --cpuset-cpus 4-7 --network sonda_leitura \
    --env-file "$PWD/logs/.env_leitor" \
    -e POSTGRES_USER=leitor -e POSTGRES_DB=sombra -e TZ=America/Sao_Paulo \
    -e DJANGO_SETTINGS_MODULE=config.settings.sombra \
    --mount "type=bind,source=$1,target=/app,readonly" \
    -w /app saas-hasner-core:latest python -B -c '
from django.conf import settings
from django.core.management import execute_from_command_line

settings.LOGGING_CONFIG = None
execute_from_command_line([
    "manage.py", "tenant_command", "shell", "--schema=juliani",
    "--command", "exec(__import__(\"sys\").stdin.read())",
])
' < "$SONDA"
}

antes=$(medir "$BASE_APP") && depois=$(medir "$CURA_APP")
```

Para medir a **RAMO2 histórica**, `BASE_APP` é o `app/` de uma árvore existente no primeiro pai documentado do pouso, `175155eb8`, e `CURA_APP` é o `app/` da cópia certificada em `a2df72fdf`. Para medir um delta **adicional da D1**, é preciso uma árvore candidata sobre a mesma base. O `resto_c1` reporta delta de produção zero e essa candidata fica [nao verificado]. Compare `hoje` pela chave `(comp, empresa_id, colaborador_pk, rubrica)`, na união das duas saídas e com o mesmo gravado. Quando a chave aparece em só uma saída, o lado omitido vale `gravado`, pois a sonda omite igualdades. Cada execução captura seu próprio `agora`, então o anexo não comprova que duas rodadas têm o mesmo relógio de referência. `app/docs/RELATO.md:417` `app/docs/RELATO.md:21494` `app/docs/RELATO.md:21535` `app/docs/RELATO.md:21622` `script.py:31` `script.py:57–73`

## 06/12 13:36 · sessao 90bb488e7f58 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code roda Rescisao e Contrato na pista e encaminha ao opus | onde: folha/tests/test_rescisao.py:7  
leis lidas: L-126 (`docs/LEIS.md:147`), L-073 (`docs/LEIS.md:100`), CODEX-FAZ-TUDO-2811-1735 (`docs/PROMPTS.md:3258`), WRAPPER-JA-2811-1840 (`docs/PROMPTS.md:3265`)

**M8 corrigido e passando.** A c10 passou a enviar `para_apuracao=True`. No M8, só `turno_aberto=True` preenche `datas_turno_aberto` e leva `folha_manda` a chamar o dublê de `turno_aberto_de`. O dublê rejeitava a palavra-chave com `TypeError`. O calendário convertia a falha em oferta `None` e a tarefa publicava `('nao_sei', None, None)`. Retirar só a palavra-chave em memória fez a c10 original passar. O diff completo com `5f90d9407` está [nao verificado]. [Caminho completo e referências em r.md](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/r.md:5)

O dublê agora exige `para_apuracao=True` e continua verificando o instante e o dia civil. A asserção original segue intacta. No caminho real, `turno_aberto_de` chega a `turno_aberto_vivo`, que consulta `expiracao_da_aberta`. O M8 intercepta essa chamada no dublê. [Dublê:88](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/chamados/tests/e3_lu3_apoio.py:88) · [M8:788](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/chamados/tests/test_e3_degrau_dono_e_porta.py:788) · [Cadeia do juiz](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/r.md:8)

- **RED e verde.** Com `timezone.now` congelado em 10/11 e 06/12, houve zero leituras do relógio. Antes, o M8 falhou nos dois instantes com `('nao_sei', None, None) != ('admin', 'porta_acao', 'resolver_dia')`. Depois, passou nos dois instantes e nos 12 casos da classe. [Resultados:12](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/r.md:12) [nao verificado]
- **Mutantes.** Omitir `para_apuracao=True` ou trocar `True` por `False` na chamada de produção fez cada mutante falhar na asserção original do M8. [Chamada:450](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/relatorios/cartao_pela_celula.py:450)
- **Rescisão e contrato.** `test_rescisao.py` parou na importação de `django.conf` e `test_contract_juiz_expiracao.py` na de `django.test`. As falhas individuais no executor Django estão [nao verificado]. Os dois casos AST do contrato passaram na execução auxiliar com `unittest` e varredura restrita aos arquivos autorizados. O módulo inteiro de chamados teve um erro por falta de `django.utils`, em `test_consulta_default_preserva_em_lote_e_agora_atual`. [Resultados:14](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/r.md:14)

## 06/12 13:31 · sessao 2edea011adbc · REMEDE-R1-0612 · sonda · origem=Code

RESUMO: achado | proximo: repassar a saida integral | onde: app/ponto/management/commands/e6_oraculo.py:430  
leis lidas: LEI-AKITA 2 e 8 (CLAUDE.md:14 e CLAUDE.md:29), L-002 (app/docs/LEIS.md:60), L-084 (app/docs/LEIS.md:116), L-099 (app/docs/LEIS.md:122), L-114 (app/docs/LEIS.md:154), papel sonda (.claude/skills/codex-e-agentes/SKILL.md:16)

O único `rc_sombra` no anexo é `0`. O achado registrado é de 37 dias-colab `ESTRUTURA`. A transcrição abaixo reproduz o anexo da REMEDE-R1-0612, competência 11/2026, com carimbo informado de 06/12 06:04. A execução, o carimbo e os valores têm como fonte o anexo fornecido [nao verificado] de forma independente.

```text
sonda_leitura: script.py [610485ed8a793071] no cpuset 4-7, lendo sombra como leitor (LEITURA)

AUTORIDADE {'dia_sem_lavratura_no_espelho': 9397, 'dias_comparados': 7795, 'bate_ate_10min': 7440, 'dia_batida_impar': 398, 'diverge_acima_60': 270, 'dono_BATIDA': 245, 'impar_que_DIVERGE': 254, 'impar_no_conjunto_do_dia': 249, 'impar_dentro_da_faixa': 216, 'dia_isento_ou_ausencia': 1758, 'e6_zero_esp_trabalho': 23, 'dono_CADASTRO': 73, 'esp_zero_e6_trabalho': 41, 'impar_FORA_da_faixa': 38, 'dia_sem_trabalho_ambos': 146, 'impar_que_BATE': 144, 'dono_ESTRUTURA': 37, 'esp_desconta_janela_declarada': 279, 'diverge_10_60': 21, 'impar_SO_POR_CORTE_do_oraculo': 5}
AUTORIDADE erros no espelho: 0
AUTORIDADE BATE (ate 10 min): 95.4% de 7795 dias comparados
AUTORIDADE dos que divergem: 216 dentro da faixa piso..teto (indecidivel sem DNA), 38 FORA da faixa (contraditorio)
AUTORIDADE paridade de quem: 249 com contagem impar no conjunto do dia (falta OU sobra batida), 5 partidos SO pelo corte do proprio oraculo
AUTORIDADE ESTRUTURA    37 dia-colab     165.1 h   22 colabs   o sistema se contradiz ou calcula errado DADO o cadastro -- fila 1
AUTORIDADE CADASTRO     73 dia-colab     284.3 h   33 colabs   o DNA nao descreve as batidas -- lista do admin, nao codigo
AUTORIDADE BATIDA      245 dia-colab    1339.7 h  124 colabs   falta ou sobra batida -- lista do admin, nao codigo
AUTORIDADE SOMA        355   <- tem de ser igual a soma das classes (355)
AUTORIDADE colabs com divergencia: 157
CSV_POR_DONO {'BATIDA': 245, 'CADASTRO': 73, 'ESTRUTURA': 37} TOTAL 355
CSV_PARIDADE {('IMPAR', 'BATIDA'): 200, ('par', 'CADASTRO'): 21, ('IMPAR', 'CADASTRO'): 52, ('par', 'ESTRUTURA'): 35, ('par', 'BATIDA'): 45, ('IMPAR', 'ESTRUTURA'): 2}
CAB emp|colab|dia|dono_da_divergencia|esp_min|piso_min|teto_min|dif|classe|paridade|dono_da_paridade|veredito
ESTRUTURA 4|37|2026-11-14|ESTRUTURA|241|0|0|-241|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|112|2026-10-21|ESTRUTURA|546|838|838|292|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 3|112|2026-10-22|ESTRUTURA|541|835|835|294|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 3|113|2026-10-30|ESTRUTURA|242|0|0|-242|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|113|2026-11-01|ESTRUTURA|241|0|0|-241|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|114|2026-11-08|ESTRUTURA|439|429|499|-10|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 3|114|2026-11-15|ESTRUTURA|499|440|499|-59|diverge_10_60|par|4|feriado |n_batidas=4
ESTRUTURA 3|130|2026-10-29|ESTRUTURA|335|672|730|337|diverge_acima_60|par|1|trabalhou |n_batidas=4
ESTRUTURA 2|200|2026-10-29|ESTRUTURA|180|0|0|-180|e6_zero_esp_trabalho|par|3|em_aberto |n_batidas=0
ESTRUTURA 2|200|2026-11-02|ESTRUTURA|180|0|0|-180|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|200|2026-11-03|ESTRUTURA|420|598|720|178|diverge_acima_60|par|5|trabalhou |n_batidas=8
ESTRUTURA 2|220|2026-11-10|ESTRUTURA|337|430|486|93|diverge_acima_60|par|1|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-09|ESTRUTURA|551|597|610|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-10|ESTRUTURA|551|598|611|47|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-11|ESTRUTURA|550|598|611|48|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-13|ESTRUTURA|551|597|611|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-17|ESTRUTURA|553|598|612|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-18|ESTRUTURA|550|596|610|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-19|ESTRUTURA|554|599|613|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|296|2026-11-02|ESTRUTURA|345|0|0|-345|e6_zero_esp_trabalho|par|0|trabalhou |n_batidas=0
ESTRUTURA 2|302|2026-11-20|ESTRUTURA|296|0|0|-296|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|334|2026-11-17|ESTRUTURA|300|682|805|382|diverge_acima_60|par|4|em_aberto |n_batidas=4
ESTRUTURA 2|382|2026-11-10|ESTRUTURA|418|0|0|-418|e6_zero_esp_trabalho|par|3|trabalhou |n_batidas=0
ESTRUTURA 2|382|2026-11-11|ESTRUTURA|437|854|949|417|diverge_acima_60|par|5|trabalhou |n_batidas=8
ESTRUTURA 2|516|2026-10-23|ESTRUTURA|361|0|0|-361|e6_zero_esp_trabalho|par|2|folga |n_batidas=0
ESTRUTURA 2|727|2026-11-10|ESTRUTURA|307|0|0|-307|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|841|2026-11-16|ESTRUTURA|178|0|0|-178|e6_zero_esp_trabalho|par|2|folga |n_batidas=0
ESTRUTURA 2|874|2026-10-22|ESTRUTURA|667|383|383|-284|diverge_acima_60|par|3|trabalhou |n_batidas=2
ESTRUTURA 2|884|2026-11-08|ESTRUTURA|679|699|739|20|diverge_10_60|par|4|rejeitado |n_batidas=4
ESTRUTURA 3|909|2026-11-11|ESTRUTURA|831|245|374|-586|diverge_acima_60/FORA|IMPAR|CORTE_do_oraculo|trabalhou |n_batidas=4
ESTRUTURA 2|922|2026-10-29|ESTRUTURA|577|402|478|-175|diverge_acima_60|par|3|trabalhou |n_batidas=4
ESTRUTURA 2|922|2026-11-01|ESTRUTURA|1382|68|68|-1314|diverge_acima_60|par|4|trabalhou |n_batidas=2
ESTRUTURA 2|922|2026-11-02|ESTRUTURA|419|282|479|-137|diverge_acima_60/faixa|IMPAR|CORTE_do_oraculo|trabalhou |n_batidas=4
ESTRUTURA 2|935|2026-11-18|ESTRUTURA|720|160|160|-560|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 3|996|2026-10-28|ESTRUTURA|0|580|580|580|esp_zero_e6_trabalho|par|1|folga |n_batidas=2
ESTRUTURA 3|996|2026-11-10|ESTRUTURA|443|1026|1116|583|diverge_acima_60|par|5|em_aberto |n_batidas=6
ESTRUTURA 2|1010|2026-11-05|ESTRUTURA|982|687|747|-295|diverge_acima_60|par|3|trabalhou |n_batidas=4
FIM_LISTA
E6_COLABS_DIVERGENTES 157
FIM_SONDA
rc_sombra=0
```

## 06/12 13:29 · sessao faf0c4f5e5ed · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar o RED-CERTO com Django e encaminhar ao opus | onde: app/manage.py:11  
leis lidas: L-061, L-085, L-088, L-092, L-099, L-124, L-126, L-129 e L-130 (`app/docs/LEIS.md:95,117,120,125,122,145,147,149,151`) | corte A-TELA (`app/docs/CORTES.md:649`) | RED-CERTO (`app/docs/PROMPTS.md:3258,3265,3578`)

Implementei a cura na cópia. O juiz existente acusa `FURO_PARCIAL` quando o turno encerrou, há batida sem par, as lâmpadas estão acesas e o realizado fica abaixo do previsto. O cartório grava `batida_sem_par` na ata, passa o marco ao escritor de `batida_ausente` e repassa após o carimbo. A pergunta usa os motivos existentes `orfao_14h` para pedir saída e `saida_sem_entrada` para pedir entrada. A identidade continua na porta `PerguntaDisputa.abrir`, por colaborador, motivo e dia do turno. **Single Writer Principle.** `app/ponto/supra_juiz.py:482`, `app/ponto/services/cartorio.py:1587,2034`, `app/ponto/management/commands/detectar_ausencias.py:783`, `app/chamados/services/disputa_emissao.py:1203`, `app/chamados/models.py:3273`.

**RED-CERTO.** Na base, o teste sem banco falhou porque o classificador devolveu `None` para `FURO_PARCIAL`. Na cópia, passaram **39 testes sem banco**, incluindo cinco da obra e os vizinhos de turno, sobras, repasse e app. A suíte ORM parou ao importar Django. O RED de ponta a ponta pelo motivo exato «nenhuma pergunta nasceu» e a confirmação do gravado exportado ficam **[nao verificado]**. `app/ponto/tests/test_atela_pergunta_sem_par.py:30`, `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:87,161`, `app/ponto/tests/test_os6_turno_aberto_saida.py:92`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:38`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:206`, `app/chamados/tests/test_e3_pendentes_app.py:118`, `app/manage.py:11`.

| RED | Mutante |
|---|---|
| 3 | Apagar o `out.append` em `app/ponto/supra_juiz.py:485` fez voltar o `None`. Suprimir o repasse do marco em `app/ponto/management/commands/detectar_ausencias.py:783` deve devolver zero perguntas no ORM [nao verificado]. |
| 4 | Desativar o ramo de marco apagado em `app/ponto/supra_juiz.py:434` fez sumir o protesto tipado. |
| 5 | Ignorar o marco no lastro em `app/ponto/services/lastro.py:179` devolveu `None` para o marco ainda aberto. Retirar o dedup do repasse ou a recusa `premissa_regularizada` são os mutantes ORM [nao verificado]. `app/chamados/services/disputa_emissao.py:848`, `app/chamados/models.py:1416`. |
| 6 | Retirar as guardas de turno encerrado, dia cheio ou ausência aprovada produziu `FURO_PARCIAL` indevido. Aceitar sobra repetida como saída órfã também falhou. O controle de encaminhamento às espúrias está no ORM [nao verificado]. `app/ponto/supra_juiz.py:482`, `app/escala/orfa_classe.py:48`, `app/ponto/services/cartorio.py:1101`. |
| 7 | Contornar a guarda de competência entregue em `app/ponto/services/cartorio.py:1587` deve fazer aparecer o marco na ata exportada [nao verificado]. `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:161`. |

**Arquivos tocados.** Além dos arquivos da cura e dos dois testes citados acima, a leitura do marco na ata e no lastro passa por `app/escala/orfa_classe.py:48`, `app/escala/services/leitor_celula.py:506`, `app/ponto/services/lastro.py:62` e `app/chamados/juizes.py:567,1053`.

**Quem lê.** A-TELA e gaveta consultam a pergunta datada. App e API publicam o questionário. Painel e fio leem o chamado e a pergunta vinculada. Folha lê protestos para retenção e perguntas para a prévia. Efeito nessas superfícies em produção [nao verificado]. `app/colaboradores/services/calendario.py:602`, `app/colaboradores/services/drawer.py:110`, `app/chamados/services/pergunta_no_app.py:70`, `app/api/views.py:1139`, `app/chamados/services/painel.py:96`, `app/chamados/services/fio.py:323`, `app/folha/export.py:1298`, `app/folha/previa.py:65`.

## 06/12 13:24 · sessao 6373ae987ebf · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: achado | proximo: medir 10 e 11/2026 na sombra antes do pouso | onde: app/docs/PROMPTS.md:3579
leis lidas: LEI-AKITA 2, 8 e 9 (`CLAUDE.md:14–16`, `:29–32`), DINHEIRO 1–3 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:15–44`), L-085, L-086, L-092, L-097, L-110 e L-113 (`app/docs/LEIS.md:115–118`, `:125`, `:136`, `:155–156`), GUARDA_COMPETENCIA (`app/ponto/services/fechamento.py:38–51`), CINCO item 1 e aval HERANCA-PELO-CINCO-0612-1315 (`app/docs/PROMPTS.md:3462`, `:3579`), RAMO2-LEI-A (`app/docs/CORTES.md:657`).

```python
import logging
from decimal import Decimal

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from folha.export import competencia_entregue
from ponto.management.commands.recalcular_fechamento import RUBRICAS
from ponto.models import FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

ano = 2026
rubrica_feriado = "horas_extras_100_feriado"
rubricas = (rubrica_feriado, *(r for r in RUBRICAS if r != rubrica_feriado))
ausente = "AUSENTE"
pares_medidos = total_linhas = 0
exportadas_ignoradas = []
nivel_log = logging.root.manager.disable

with transaction.atomic():
    try:
        if not getattr(settings, "HASNER_SOMBRA", False) or connection.schema_name != "juliani":
            raise SystemExit("FIM_SONDA status=erro motivo=ambiente_fora_da_sombra_juliani")

        logging.disable(logging.CRITICAL)
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

        agora = timezone.now()
        empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))

        for mes in (10, 11):
            competencia = f"{mes:02d}/{ano}"
            for empresa_id in empresas:
                if competencia_entregue(empresa_id, mes, ano):
                    exportadas_ignoradas.append(f"{competencia}@{empresa_id}")
                    continue

                mensais = FechamentoMensal.objects.filter(
                    mes=mes, ano=ano, colaborador__empresa_id=empresa_id,
                ).order_by()
                gravados = {
                    pk: dict(zip(rubricas, valores))
                    for pk, *valores in mensais.values_list("colaborador_id", *rubricas)
                }
                if not gravados and not universo_da_competencia(mes, ano, empresa_id).exists():
                    continue

                motor = recalcular_fechamento_mes(
                    mes, ano, empresa_id,
                    somente_leitura=True, propagar_falha=True, agora=agora,
                )
                pares_medidos += 1
                contagem = dict.fromkeys(rubricas, 0)
                for pk in sorted(gravados.keys() | motor.keys()):
                    linha_gravada = gravados.get(pk)
                    linha_motor = motor.get(pk)
                    for rubrica in rubricas:
                        gravado = ausente if linha_gravada is None else linha_gravada[rubrica]
                        hoje = ausente if linha_motor is None else linha_motor[rubrica]
                        if isinstance(gravado, Decimal) and isinstance(hoje, float):
                            hoje = Decimal(str(hoje))
                        if gravado == hoje:
                            continue

                        contagem[rubrica] += 1
                        total_linhas += 1
                        print(
                            f"LINHA comp={competencia} empresa_id={empresa_id} "
                            f"colaborador_pk={pk} rubrica={rubrica} "
                            f"gravado={gravado if gravado is not None else 'NULL'} "
                            f"hoje={hoje if hoje is not None else 'NULL'}"
                        )

                for rubrica, quantidade in contagem.items():
                    print(
                        f"CONTA comp={competencia} empresa_id={empresa_id} "
                        f"rubrica={rubrica} linhas={quantidade}"
                    )
    finally:
        transaction.set_rollback(True)
        logging.disable(nivel_log)

print(
    f"FIM_SONDA status=ok pares_medidos={pares_medidos} linhas={total_linhas} "
    f"exportadas_ignoradas={','.join(exportadas_ignoradas) or '-'}"
)
```

- **Retorno real.** `recalcular_fechamento_mes` preenche `leitura[colab.pk]` e, com `somente_leitura=True`, retorna esse mapa. Na chamada acima, cada valor é um dicionário `{campo: valor}` montado a partir de `CAMPOS`. `RUBRICAS` reutiliza essa lista e retira `mes` e `ano`. `app/ponto/services/fechamento.py:1351–1357`, `:1554–1557`, `:2056–2060`; `app/ponto/management/commands/recalcular_fechamento.py:32–54`.
- **Escopo e contagem.** A sonda consulta `competencia_entregue` antes de carregar o gravado ou chamar o motor. Para cada empresa e competência elegível, compara a união dos PKs do gravado e do retorno do motor, que usa `universo_da_competencia` e a janela da empresa. `AUSENTE` indica falta da linha no respectivo lado. `NULL` indica campo nulo numa linha existente. Cada `CONTA` soma as `LINHA` da mesma empresa, competência e rubrica, inclusive quando a contagem é zero. A 09 fica fora do laço. `app/folha/export.py:661–699`; `app/ponto/services/fechamento.py:38–51`, `:550–565`, `:716–723`, `:824–831`, `:1328–1339`; `app/ponto/models.py:484–488`.
- **Atribuição à regra.** Com o gravado e o motor de hoje, a sonda entrega o diff total. O motor publica o dia herdado por par no resultado intermediário, e o retorno do recálculo contém os valores mensais. Mesmo quando o motor encontra o caso D/D+1, a ocorrência por si só não demonstra a causa do delta mensal. Isolar esse efeito exigiria duas apurações dos mesmos insumos, com a regra como única diferença. A atribuição dos deltas desta frota fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2660–2691`, `:2738–2745`, `:3011–3015`; `app/ponto/services/fechamento.py:2056–2060`; `app/ponto/services/diff_frota.py:7–12`.
- **Envelope.** A chamada prevista é `bin/sonda_leitura.sh --sombra <arquivo.py>`, com `SONDA_ARVORE=<cópia>/app` para selecionar esta árvore. O envelope usa o schema `juliani`, monta a árvore em leitura e tem escritas próprias de credencial, temporário e trilha. As leituras e comparações do Python ficam na transação, e `FIM_SONDA status=ok` sai depois do rollback. Execução na sombra, PKs, valores e contagens reais [nao verificado]. `bin/sonda_leitura.sh:84–95`, `:115–143`, `:216–240`, `:245–250`; `app/chamados/management/commands/medir_ramo_slot_celula.py:264–268`.

_10945 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
