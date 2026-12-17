# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 15:15** · publicado em **17/12/2026 15:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 17/12 15:14 · sessao 7c7f7bc0b22c · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: comprovar os mutantes por assertiva e conferir a drenagem antes do pouso | onde: CLAUDE.md:173 [nao verificado]

**Os três bloqueios de formato do x_1 vão ao saldo.** O bloqueio que resta é a comprovação dos mutantes, obrigatória para concorrência. A trilha raspada traz 16 `RESERVADO` com detalhe `-`, 16 `LANCADO` com PID único e zero `FIM`. A sessão informou que os 16 PIDs já saíram e que os gatilhos estão fora da cabeça dos respectivos `PROXIMO`. A conferência ao vivo no instante do pouso e o vínculo Git da cópia com o hash pedido ficam [nao verificado]. `CLAUDE.md:163–174`, `x_2_trilha_viva.txt:1–44`. [nao verificado]

### Os três achados do x_1

| Achado | Trilha exigida e exame dos escritores | Veredito |
|---|---|---|
| **1. Reserva f2 sem inode prende a obra** | Exige, no mesmo par e geração, `RESERVADO` com três campos, `LANCADO` com executor e leitor e ausência de `FIM`. Isso entra nas reservas abertas da obra, enquanto cron e baixa exigem o quarto campo. A main grava `-` e um PID. A f4 grava quatro campos na reserva antes do GO e cinco no `LANCADO`, inclusive quando o PID do leitor fica `0`. Uma passagem antiga que termine de gravar durante a troca ainda escreve o formato antigo da main. `x_4_escritor_da_main.txt:18–21`, `bin/rc_sem_colher.py:337–344`, `bin/rc_sem_colher.py:389–394`, `bin/rc_sem_colher.py:493–494`, `bin/rc_sem_colher.py:744`, `bin/acorda.py:427–429`, `bin/acorda.py:484–487`, `bin/acorda.py:592–618`. | **Saldo, sem produtor.** |
| **2. Veto legado barra B, comprovadamente distinto de A** | Exige `RESERVADO` com a identidade de A seguido de `LANCADO` com PID único e sem `FIM`. Com três campos, o parser marca a tentativa como legada e o veto usa o caminho, mesmo com B e outro lançador. A main fornece o PID único e deixa a identidade ausente. A f4 fornece a identidade e grava o `LANCADO` com cinco campos. O selo fabrica a combinação híbrida no helper `lancamento`. Trocar o recibo no mesmo caminho testa a listagem. O teste de elegibilidade usa outro caminho. `x_4_escritor_da_main.txt:18–21`, `bin/acorda.py:574–618`, `bin/rc_sem_colher.py:389–394`, `bin/rc_sem_colher.py:489–490`, `bin/rc_sem_colher.py:550–552`, `bin/rc_sem_colher.py:740–742`, `bin/tests/test_colher_rc.sh:172–179`, `bin/tests/test_colher_rc.sh:1360–1372`. | **Saldo, sem produtor.** |
| **3. Colheita rearma um legado já disparado** | Exige `LANCADO` de PID único sem reserva vinculante e um `FIM` que case por par, geração e PID. Exige ainda o mesmo verde, a V6 e o plano antigo. O parser aceita esse `FIM` e o veto por caminho cai. Sem vínculo, o consumo do plano armado falha e a colheita pode publicar o novo lançador. A main encerra sua escrita no `LANCADO`. Mesmo com o executor antigo vivo na troca, o `RC` do titular sai pelo protocolo. O leitor que converte esse retorno em `FIM` é criado pela própria partida f4 e recebe aquele par, geração e PID. O cron exige quatro campos e prova da saída de ambos os processos. A baixa recusa a tentativa legada porque ela já fica fora das abertas. `x_4_escritor_da_main.txt:18–21`, `bin/codex_admissao.py:301–306`, `bin/acorda.py:373–379`, `bin/acorda.py:427–429`, `bin/acorda.py:480–487`, `bin/acorda.py:529–540`, `bin/acorda.py:611–618`, `bin/rc_sem_colher.py:337–338`, `bin/rc_sem_colher.py:418–420`, `bin/rc_sem_colher.py:489–490`, `bin/rc_sem_colher.py:793–796`, `bin/colher_rc.py:130–139`, `bin/colher_rc.py:169–170`. | **Saldo, sem produtor.** |

### Conferência no pouso [nao verificado]

Para os itens 1 e 2, a ausência do formato híbrido decorre dos escritores. Para o item 3, dá para garantir também a ausência de sobreposição operacional. Suspenda novas chamadas da ACORDA, deixe a passagem antiga terminar de gravar e confira no mesmo namespace de PIDs da ACORDA. O comando abaixo deve sair com `0` e sem linhas. Ele acusa PID legado ainda presente, `FIM` ou desvio do formato da main e `RESERVADO` antigo sem `LANCADO`. Como a main guarda só o número, PID reaproveitado também impede essa conferência. A execução em produção fica [nao verificado]. `app/config/crons.py:343–347`, `x_4_escritor_da_main.txt:18–21`, `bin/acorda.py:194–198`, `bin/rc_sem_colher.py:389–394`.

```sh
pids_acorda=$(ps -e -o pid=) &&
awk -F '\t' -v pids="$pids_acorda" '
  BEGIN {
    n = split(pids, lista, /[[:space:]]+/)
    for (i = 1; i <= n; i++) presente[lista[i] + 0] = 1
  }
  { chave = $4 SUBSEP $5 SUBSEP $6 }
  $2 == "RESERVADO" && $7 == "-" { reserva[chave] = $0 }
  $2 == "LANCADO" && $7 ~ /^[0-9]+$/ { delete reserva[chave] }
  NF != 7 || $2 == "FIM" ||
    ($2 == "RESERVADO" && $7 != "-") ||
    ($2 == "LANCADO" && ($7 !~ /^[0-9]+$/ || (($7 + 0) in presente))) {
      print
      falhou = 1
    }
  END {
    for (chave in reserva) { print reserva[chave]; falhou = 1 }
    if (falhou) exit 1
  }
' logs/acorda/disparos.tsv
```

### Mutantes

O trecho de `x_9` citado no laudo exibe o `EIO` que `sem_marca_orfa` injeta de propósito. A colheita imprime esse erro e retorna `1`, resultado que o próprio caso exige. A mensagem é compatível com o caso passando. A morte efetiva dos três mutantes, a assertiva de cada execução e os diffs exatos ficam [nao verificado]. O selo aceita seleção por nome e imprime `FALHA <caso>` com traceback quando uma assertiva cai. `x_9_red.txt:1–4` conforme citado em `x_1_laudo_f4.md`, `bin/tests/test_colher_rc.sh:31–32`, `bin/tests/test_colher_rc.sh:846–861`, `bin/tests/test_colher_rc.sh:1443–1456`, `bin/colher_rc.py:191–193`.

| Regra retirada | Caso e assertiva que devem cair |
|---|---|
| Veto do legado por gatilho | `lancado_legado_por_gatilho` troca o lançador e exige **zero GO** para o mesmo gatilho. A trilha deve ficar idêntica e a pendência deve voltar à sessão. `bin/tests/test_colher_rc.sh:1335–1357`. |
| Consumo do plano armado volta a aceitar só a hora | `lancado_legado_por_gatilho` repõe um recibo com hora anterior ao `LANCADO` e exige que apareça em **`RC SEM COLHER`**. `retry_par_publicado` também pega o fallback amplo ao exigir recusa quando o `LANCADO` é de outro lançador. `bin/tests/test_colher_rc.sh:719–745`, `bin/tests/test_colher_rc.sh:1360–1366`. |
| Baixa deixa passar reserva sem inode válido | `baixa_sem_inode` exige **rc 1, motivo `dispositivo:inode` e trilha idêntica** para inode ausente ou inválido. Com inode válido, exige a recusa enquanto a lease da pasta movida vive e um único `FIM` manual depois que ela solta. `bin/tests/test_colher_rc.sh:1291–1332`. |

**Mutante provável do x_1, retirar só a checagem do PID do leitor:** o selo deixa o executor vivo e põe o leitor em `0 ?`, portanto essa assertiva continua protegida pela checagem do executor. O RED que falta isola **executor morto, lease solta e leitor vivo à espera de `lanca.lock`**. Nessa condição, a baixa deve recusar pelo PID do leitor e deixar a trilha intacta. A execução do mutante fica [nao verificado]. `bin/tests/test_colher_rc.sh:1282–1288`, `bin/acorda.py:367–379`, `bin/acorda.py:488–491`.

## 17/12 15:13 · sessao 05908b63d5b3 · O317 · verificador · origem=Code

RESUMO: verde | proximo: registrar RESPONDIDA no RELATO e seguir a fila | onde: app/docs/RELATO.md:5

**A resposta fecha a divergência do item 3.** Ronald nomeou as três donas e as três fatias constam no BACKLOG vivo. `x_resposta_ronald.txt:1` · `x_backlog_vivo.txt:1` · `x_backlog_vivo.txt:3` · `x_backlog_vivo.txt:4`

- **A1 → O69**, como fatia latente, sem construtor. Só reabre com caso medido. `x_resposta_ronald.txt:1` · `x_backlog_vivo.txt:1`
- **B3 → PORTA-DO-EXPORT-SEM-BECO**, como fatia seguinte ao pouso de `HE-RETEM-SO-O-COLAB-1712-1445`, com RED pela porta real antes da cura. `x_resposta_ronald.txt:1` · `x_backlog_vivo.txt:3` [nao verificado]
- **B7 → PAUTA-09-TERCEIRO-LADO**, com RED pela porta real antes da cura e o gravado da 09 intacto. `x_resposta_ronald.txt:1` · `x_backlog_vivo.txt:4`

**B1 segue na O317. B8 segue em obra própria, `RECALCULO-APAGA-APROVACAO`, e vem primeiro.** B1 vem depois de B8 e antes de qualquer aplicação do passivo, que segue vedada neste aval. `x_aval.txt:1` · `x_backlog_vivo.txt:2` · `app/docs/BACKLOG.md:3343` · `app/docs/BACKLOG.md:3344`

**Não sobrou divergência da primeira conferência.** A marca `RESPONDIDA` no RELATO vivo e a abertura do `PROXIMO.md` da Pauta ficam [nao verificado]. `app/docs/RELATO.md:9033` · `x_resposta_ronald.txt:1`

## 17/12 15:13 · sessao b49ca456e049 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | obras prontas 0 | proximo: seguir a c53 da INTERVALO no censo atualizado | onde: app/docs/RELATO.md:9082

Percorri de **F6F7-LEI3-PELA-LEITURA** até **LIMPEZA-3-ORIGEM-1212-2010**, última das 80 linhas deste trecho. O marcador `OBRAS:FIM` está na linha seguinte. A INTERVALO já tem retomada registrada, e nenhuma outra linha do trecho demonstrou condições para abrir uma vaga agora. Identidade Git da cópia com o hash informado [nao verificado]. `app/docs/BACKLOG.md:2885,2964,2965` · `app/docs/RELATO.md:9082`

A ENTRADA-DE-OBRA exige defeito atual, medida em colaboradores e dias e avaliação da solução na origem. Abaixo de 10 colaboradores, abrir obra exige dinheiro errado já exportado. A moratória geral de ferramenta caiu, mas os cortes específicos continuam valendo. B3 de mão única incide no merge. Estado atual de B3 por obra, quando o registro não o identifica, [nao verificado]. `CLAUDE.md:159,233,236` · `app/docs/RELATO.md:4506` · `app/docs/PROMPTS.md:3502` · `bin/mao_unica.py:10`

### Da F6F7 às sondas de batida

| Linha da fila | Julgamento |
|---|---|
| `app/docs/BACKLOG.md:2885` | **F6F7-LEI3-PELA-LEITURA** já tem pouso registrado. Na cópia, `_pela_decisao` já recebe `leitura`. O serviço também consta em voo na API-RETIDOS e na PORTA-DO-EXPORT. `app/docs/BACKLOG.md:2496` · `app/chamados/services/tarefa_do_dia.py:150` · `x_arquivos_em_voo.md:19,184` |
| `app/docs/BACKLOG.md:2886` | **RAIA-INTERVALO** é a ordem da vaga 2. O complemento respondeu a lei da irmã e deu a vez ao DXG, com LOTE na seguinte. Cada fatia conserva suas travas. `app/docs/PROMPTS.md:2566,2569` |
| `app/docs/BACKLOG.md:2887` | **INTERVALO-SEM-PREVISTO** espera **RAIZ-DA-DISPUTA-REAGE-A-REGEN**. O caso reproduz pergunta que sobreviveu à troca do DNA da célula. A medida é **88 de 2.403 perguntas**, em comp. 11. Colaboradores e dias distintos [nao verificado]. |
| `app/docs/BACKLOG.md:2888–2890` | **TELA-VOLTA** fechou sem obra com **1 caso**. **TELA-LINK** pousou. **MAIN-ESCALA** registrou main verde e atribuiu a falha ao teste no diff da E4B. A cura C4 estava fora do aval daquela leitura. |
| `app/docs/BACKLOG.md:2891–2892` | **ORDEM-PONTEIRO** já teve construtor e revisão da c1. A troca literal para a ordem 1150 foi superada pelo ponteiro atual. Pouso do saldo do juiz [nao verificado]. **PISTA2-JA** está cumprida. O registro mede cinco idas à VM, disponibilidade simultânea da pista 2 [nao verificado]. `app/docs/BACKLOG.md:8,2009` · `app/docs/RELATO.md:13897,13903` |
| `app/docs/BACKLOG.md:2893` | **RAIZ-DA-DISPUTA-REAGE-A-REGEN** está registrada para depois da **ACORDA fatia 2**. A implantação da ACORDA-USO é de outra fatia. A linha mede **66 perguntas abertas**, 26 na comp. 11. Colaboradores e dias distintos [nao verificado]. `app/docs/BACKLOG.md:2132,2393,2545` |
| `app/docs/BACKLOG.md:2894–2895` | **CONTRASTE-COMP11** e a **CONTRAPROVA V2** são leituras. A contraprova reserva os casos 6–10 para depois do pouso de INTERVALO. |
| `app/docs/BACKLOG.md:2896` | **ESCOPO-POR-BASE** espera a **ACORDA fatia 2**. O defeito permanece na cópia. Os KPIs contam postos diretamente e o painel parte do conjunto geral. O juiz ainda recorta supervisão pela empresa dos setores. O censo é de **33 leitores de tela/KPI e 17 usos internos**. Colaboradores e dias [nao verificado]. Cadastrar bases sozinho não aplica o recorte nas consultas. `app/core/views.py:349,644,828` · `app/colaboradores/mixins.py:200` · `app/docs/RELATO.md:7749,7843` |
| `app/docs/BACKLOG.md:2897–2898` | **HAIKU-TRIAGEM** é registro, com **92 abonos aprovados** no universo e **21 dias** anotados. **AVISO-ABONO** já está em construção, com **14 colaboradores e 21 dias** na medida. A fatia 1 é aviso na origem. A referência à PAR no anexo precisa ser lida junto do encerramento da PAR sem pouso. Autorização posterior para toda a fatia 2 [nao verificado]. `app/docs/RELATO.md:4132` · `app/docs/CORTES.md:689,690` · `x_arquivos_em_voo.md:20–25` |
| `app/docs/BACKLOG.md:2899` | **PISTA3-CHROMIUM-SAI** já teve construção e aprovação da c15. A trava antiga da SMOKE caiu com o pouso dela. O passo documentado da própria PISTA3 é recertificar sobre a main para o pouso de instrumento. Pouso da c16 [nao verificado]. `app/docs/BACKLOG.md:853` · `app/docs/RELATO.md:6138,7302,7309` |
| `app/docs/BACKLOG.md:2900` | **INTERVALO-PRE-ASSINALADO-CONTRATO** já passou pelo controle **540/0/540** na porta real e pela remessa da medida da comp. 11. A c52 entregou 14 testes. Falta a cura da c53 com o laço mensal incluído no censo, dentro do `!` do motor para os sítios autorizados. A medida histórica da linha é **B1 74 colaboradores/207 dias** e **B2 43/93**. A sobreposição entre grupos [nao verificado]. `app/docs/RELATO.md:9062,9065,9076,9082` |
| `app/docs/BACKLOG.md:2901–2903` | **ORÁCULO-E6** foi encerrado. **APOSENTA-ORÁCULO** e **SDF-CADASTRO** ainda esperam **INTERVALO e TOLERÂNCIA**. A PAR saiu dessas esperas. A fatia SDF segue pela L-031. `app/docs/CORTES.md:690` · `app/docs/LEIS.md:79` |
| `app/docs/BACKLOG.md:2904` | **VERMELHO-DE-BASE** teve a parte Chromium pousada. Para **Fatia2RegistroTest**, o RELATO identifica a dependência do teste de um pedido retirado do documento vivo e propõe fixture estável pelo ID. É saldo do teste já diagnosticado. Pouso desse saldo [nao verificado]. `app/docs/RELATO.md:2820,2829` |
| `app/docs/BACKLOG.md:2905` | **LOTE-CONHECE-A-IRMA** tem lei respondida, mas espera a vez depois do DXG, a contagem de irmãs ambíguas e a liberação de `validacao.py`, em voo no **DESLIGADO**. O defeito está presente. `classe_do_lote` trata qualquer batida apurável na janela como conflito e não consulta `pergunta_origem`. Cadastro ou aviso não corrigem essa classificação. Colaboradores e dias [nao verificado]. `app/docs/PROMPTS.md:2569` · `app/chamados/services/validacao.py:1293,1328` · `app/ponto/models.py:40` · `x_arquivos_em_voo.md:76` |
| `app/docs/BACKLOG.md:2906–2910` | **JUIZ-DO-DIA** espera a sonda28, que decide o dono e se precisa de aval próprio. **DRY-REGEN** é roteiro de medida e exige `!` para apply. **[nome]-NA-IMPRESSÃO** fechou com **2 colaboradores/2 dias e 0 exportados**. **PRONTO-CHEGA** é condição de aceite. **SONDA-CHEGA** é leitura e registrou **21 pessoas/56 dias** no item (a), com o item (b) inconclusivo naquela foto. |
| `app/docs/BACKLOG.md:2911–2913` | **DECLARADO-X-GRAVADO** aqui é a sonda complementar. Mede **14 batidas plantadas/13 pessoas** no envelope de 3 h, sem a contagem do resíduo da janela atual ou de dias distintos [nao verificado]. A obra de produto usa `materializacao.py`, em voo. **BATIDA-DEDUP** é sonda de marcas opostas. A porta já julga a colisão, com exceção de marco próprio e tratamento distinto para ato humano. O dado cita dois colaboradores em três datas, com alcance de frota [nao verificado]. **AUDITORIA-ESPÚRIAS** é leitura. `app/docs/BACKLOG.md:2611` · `app/chamados/services/materializacao.py:824` · `app/ponto/registro_batida.py:124,213` · `x_arquivos_em_voo.md:71,116` |

### Da ordem de novembro às últimas obras

| Linha da fila | Julgamento |
|---|---|
| `app/docs/BACKLOG.md:2914–2915` | **ORDEM-VIVA-1811** é histórica. **RESPOSTAS-DE-LEI** distribui os itens pelos donos. Os itens 4, 5 e 7 aparecem como perguntas de lei, o item 1 como aval devolvido e o item 3 segue ao brief F5. Respostas posteriores para esses itens [nao verificado]. `app/docs/BACKLOG.md:2009` |
| `app/docs/BACKLOG.md:2916–2920` | **CURA-DE-FASE** já converte a virada para `date`. **C6-PROJEÇÃO** está registrada para desenho. **NASCE-EM-ENTREGUE** fechou com **0 elegíveis em 1.701 chamados**. **E4C-COMBOIOS** é leitura fechada. **CURA-DE-FASE-NO-OP** fechou pelo caminho de vínculo, com o saldo do signal em outra fatia. `app/ponto/management/commands/censo_fase_12x36.py:418` · `app/colaboradores/services/vinculo.py:324` |
| `app/docs/BACKLOG.md:2921` | **CÉLULA-TRILHA** confirma o `except` que só registra falha de trilha após reescrita, no caminho da L-007. Cruza `portas/celula.py` da **FOLHA-ONLINE**, **O10-D** e **PREVISTO-ZERADO**. O RELATO registra **0 ocorrências** da mensagem nos logs cobertos desde 14/12 08:19. Incidência anterior, colaboradores e dias [nao verificado]. Uma contagem de carimbos não mede as falhas. `app/ponto/portas/celula.py:433,449,545,563` · `app/docs/LEIS.md:65` · `app/docs/RELATO.md:8280` · `x_arquivos_em_voo.md:151,198,245` |
| `app/docs/BACKLOG.md:2922` | **CURA-DE-FASE-REVERSÃO-POR-MINUTO** tem defeito confirmado. O comando monta o mesmo nome no mesmo minuto e abre em `w` antes do `NO_OP`. Continua registrada. Colisões reais, colaboradores e dias [nao verificado]. A prevenção cabe na origem, na geração do arquivo de reversão. `app/ponto/management/commands/censo_fase_12x36.py:398,399,418` |
| `app/docs/BACKLOG.md:2923–2924` | **DISJUNTOR-CENSO** está registrado sem construção e cruza `bin/disjuntor.py` de três obras em voo. A cópia já escolhe o brief vivo para decisões, mas ainda lê e pode recusar um brief antigo antes disso. **FERIADO-12X36** exige aval próprio de motor e cruza o motor da **INTERVALO**. Os casos FN2/FD6 do selo são prova da classe, com colaboradores e dias de produção [nao verificado]. `bin/disjuntor.py:3188,3195,3245` · `x_arquivos_em_voo.md:6,17,193,239` |
| `app/docs/BACKLOG.md:2925–2927` | **FECHAMENTO-ONDE-RESOLVER**, **UI-RESCISÃO-V2** e **LISTA-DE-GESTÃO-TEM-PDF** ficam congeladas até a cobrança pelo aval. RESCISÃO-V2 ainda segue a v1 e pede confirmação do prazo com o DP. Antecipação de **ONDE-RESOLVER** [nao verificado]. `app/docs/BACKLOG.md:1523` |
| `app/docs/BACKLOG.md:2928–2930` | **VIGIA-OCIOSA** já pergunta ao juiz que considera as linhas vigentes do topo, incluindo `PAREI: !` e `lei:`. **INVENTÁRIO-POUSO** é leitura. **PISTA-E-PAR-C9** cumpriu a rota, e a parte de motor pertencia à PAR encerrada. `bin/rc_sem_colher.py:807,808` · `bin/hook_stop_fila1.py:1732` · `app/docs/CORTES.md:689` |
| `app/docs/BACKLOG.md:2931–2935` | **AVAL-CONFERIDO** já pousou. **AVAL-DO-CHAT**, **LAÇO-PARA-SOZINHO** e **LAÇO-SUITE** têm pouso registrado. **TUDO-ANDA-VAGAS** registra uma decisão de despacho de 11/12. `app/docs/RELATO.md:2395` |
| `app/docs/BACKLOG.md:2936–2941` | **JUIZ-VÊ-AVAIS** e **VOLTA-DO-MEIO** têm pouso registrado. **SELO-ALARME** fechou sem pouso. **DIETA-JANELA** foi substituída pela DIETA-CODEX, já no ar. **MENOS-E-MAIS** e **ENTRADA-DE-OBRA** pousaram juntas. `app/docs/RELATO.md:2397,2688,2689,3723` |
| `app/docs/BACKLOG.md:2942–2944` | **CODEX-EFFORT** ainda mostra `high` no ramo de leitura da cópia. O aval manda entrar sem vaga própria, e o wrapper é da **PETREA** em voo. **CANÁRIO-MODELO** é ensaio. **CODEX-UPDATE** tem testes e chamadas registrados, mas a troca do `current` conserva a espera escrita pelo comboio. Reapontamento dessa condição após o encerramento da PAR [nao verificado]. `bin/codex_pergunta.sh:1079,1089` · `app/docs/RELATO.md:2701` · `x_arquivos_em_voo.md:179` |
| `app/docs/BACKLOG.md:2945–2947` | **INTERVALO-ABAIXO-DO-MÍNIMO** pousou. O **SALDO** já recebeu conferência verde, medida registrada como **0** e relançamento da c35. A **FILA DO OPUS** reúne nove itens do laudo, detalhados abaixo. `app/docs/RELATO.md:4276,4813` |
| `app/docs/BACKLOG.md:2948–2951` | **SELO-PERFORMANCE** e **SMOKE-PRAZO** pousaram. **OVERRIDE-UMA-PAUSA** fechou com **0 modelos divergentes, 0 colaboradores, 0 colaborador-dias e 0 linhas de TXT**. **FOLHA-SEM-MOTOR** registra uma decisão de escopo e remete o defeito de feriado ao dono. |
| `app/docs/BACKLOG.md:2952–2957` | As duas primeiras **CUSTO-TURNOS** foram substituídas. A **1012-0235** já foi trabalhada e tem pouso registrado, com `bin/disjuntor.py` na lista em voo. **CONSTRUTOR-FORA-DA-VPS** vem depois dela e tem medida antes do desenho. Resultado da medida [nao verificado]. **CODEX-VOLTA-CHEIO** já teve construtor de pétrea e ficou no selo e no recibo. A cópia ainda tem teto **4**. **INTERVALO-NA-VAGA** foi cumprida. `app/docs/RELATO.md:3026,8883` · `bin/codex_admissao.py:54` · `x_arquivos_em_voo.md:17` |
| `app/docs/BACKLOG.md:2958–2960` | **HOOK-STOP-9G** tem a fatia 1 no ar no registro. A CRON também já tem pouso registrado. O saldo segue na fila própria, com o Stop real abaixo de 100 MB ainda por provar. **CODEX-WS-RETENÇÃO** espera o fechamento da HOOK e pede primeiro a simulação de alcance. **FATIA-NO-NOME** foi substituída pela 1640, em vigor, com saldo de inscrição no rito de pétrea. `app/docs/BACKLOG.md:879` · `app/docs/PROMPTS.md:3865` · `app/docs/RELATO.md:2233` |
| `app/docs/BACKLOG.md:2961` | **CRON-FILA-DO-LAUDO-C26** perdeu a espera do pouso da CRON. A folga orçada do vigia ao placar é **87 s** e o volume registrado é **cerca de 1.700 linhas/dia**. A fila ainda contém ocorrências distintas de janela, carimbo, trava e calendário. Frequência por ocorrência e impacto em colaboradores e dias [nao verificado]. `app/docs/BACKLOG.md:879` · `app/config/crons.py:801` |
| `app/docs/BACKLOG.md:2962–2964` | **ESMERIL** já tem construção e runner em verificação. **PETREA** tem a cláusula no ar e wrapper, disjuntor e selo em voo, com pouso depois da fatia 1 da ESMERIL. **LIMPEZA-3** registra **128 e 80 cópias** retiradas nos dois atos. A linha da skill segue o **PUBLICADOR** na ordem. Há pouso da p1, com efeito e itens da p2 pendentes no registro. Liberação posterior da linha da skill [nao verificado]. `app/docs/BACKLOG.md:2009` · `app/docs/PROMPTS.md:3940,3965` · `app/docs/RELATO.md:5226,9069,9079` |

### Entrada dos nove itens da fila do Opus

- **Dia `0` e `00`**. A leitura aceita as duas grafias como dia zero, e a guarda de colisão só cobre chave inteira acompanhada da string canônica. Cabe validação no cadastro. **Jornada inexistente na personalizada**. A triagem de piso avalia o padrão antes do recorte dos dias personalizados. A correção passa pelo mesmo `escala/models.py`, em voo. Colaboradores e dias dos dois itens [nao verificado]. `app/docs/BACKLOG.md:2947` · `app/escala/models.py:676,705,783,809` · `x_arquivos_em_voo.md:28,122,231`
- **Cadastro e histórico**. O primeiro ramo usa os pares recebidos ou duração. O segundo obtém as pausas do dia e segue pelas alternativas do histórico. A diferença anotada carece de contagem e cruza `juiz_batida.py` da **INTERVALO**. **Tipo antigo recusando aceite de folga**. O aceite já devolve a mensagem da `ValidationError`. A violação do tipo cabe em correção no cadastro e passa pela porta `cadastro_tipo.py` em voo. Colaboradores e dias [nao verificado]. `app/docs/BACKLOG.md:2947` · `app/ponto/juiz_batida.py:153,164` · `app/escala/models.py:356` · `app/chamados/services/limbo_folgas.py:74,91` · `x_arquivos_em_voo.md:123,192`
- **Lista do DP**. O leitor filtra pelo piso de 60. Cabe no aviso já existente se o recorte incluir os demais pisos. **Ajuste automático**. O comando chama a porta sem tratar a recusa individual ali. Cabe mostrar a recusa no comando. Colaboradores e dias [nao verificado]. `app/docs/BACKLOG.md:2947` · `app/relatorios/pendencias.py:138` · `app/escala/management/commands/ajustar_escalas_auto.py:95`
- **Cópia de tipo**. `copiar_tipo` omite `intervalo_indenizavel`, cujo padrão é `False`. O escritor `cadastro_tipo.py` está em voo. A medida das 11 cópias e **0 colaboradores com perda provada** é do achado vizinho de horários. Alcance específico da flag, dias e dinheiro exportado [nao verificado]. **ERROR de base** e **teto de 1 s** são os dois saldos de prova e smoke do laudo. `app/docs/BACKLOG.md:828,2947` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/models.py:107` · `app/docs/RELATO.md:4704` · `x_arquivos_em_voo.md:123`

Nenhuma linha ficou liberada com **só** colaboradores e dias por contar. LOTE ainda tem arquivo em comum e ordem de raia. CÉLULA-TRILHA também tem arquivo em comum e depende de evidência de falha. DXG e BATIDA-DEDUP já têm sondas na fila. Por isso, a triagem termina sem RED de obra nova e sem script adicional. `app/docs/BACKLOG.md:2905,2911,2912,2921` · `app/docs/PROMPTS.md:2569` · `app/docs/RELATO.md:8280`

## 17/12 15:12 · sessao 40b4014ecd5a · NOTURNO-NAO-APURADO · censo · origem=Code

RESUMO: achado | proximo: devolver o alcance do ! ao chat e rodar a sonda da 11 na sombra | onde: app/ponto/motor_calculo_v2.py:1655

## 1. Entrada de obra

- **O sistema já faz?** Parcialmente. O escritor já calcula o noturno com a régua do motor e desconta a pausa julgada. Na folga bloqueada, o motor apaga esse resultado depois da conta. Na entrada antecipada, o motor desloca a entrada antes da conta. A saída de um turno que cruza já tem, nas famílias habilitadas, uma ponta para trabalho e outra para a base da HE. `app/ponto/motor_calculo_v2.py:1089`, `app/ponto/motor_calculo_v2.py:1655`, `app/ponto/motor_calculo_v2.py:1894`, `app/ponto/motor_calculo_v2.py:1944`, `app/ponto/motor_calculo_v2.py:3053`
- **Quanto afeta?** O aval registra **14 colaboradores em folga** e **9 na entrada**. O núcleo do sinal de folga é **15 jornadas de 13 colaboradores com `nao`, +5.445,28 min**, mais **uma jornada de col97, +420,00 min**, total de **+5.865,28 min** nessas linhas. A decisão que o motor leu em col97 fica [nao verificado]. As duas folgas de col85 já têm noturno positivo. Seus **+21,05 min** exigem conferir a régua e as pausas, pois o bloqueio total produziria zero. `x_aval.txt:1`, `x_medida_comp11.md:9`, `x_medida_comp11.md:10`, `x_medida_comp11.md:11`, `app/ponto/motor_calculo_v2.py:1583`
- **Quanto falta medir?** As **89 jornadas de 9 colaboradores, +862,48 min**, misturam entrada, saída e possível erro de âncora. Falta apurar o **delta exclusivo da entrada** com a saída atual fixa, confirmar a folga efetivamente trabalhada e a decisão lida em cada dia, conciliar o DiaPago com o mensal/TXT e medir a 12 por colaborador e rubrica. A sobreposição entre os 14 e os 9 e o total efetivamente pago em holerite ficam [nao verificado]. Os **+659,50 min de três pares em D+1** pertencem à MOTOR-LE-O-TURNO. As linhas sem período atribuído, o par duplicado, a divergência de pausa e os cortes do pareador ficam fora da soma desta fatia. `x_aval.txt:1`, `x_medida_comp11.md:12`, `x_medida_comp11.md:13`, `x_medida_comp11.md:14`, `x_medida_comp11.md:15`, `x_medida_comp11.md:16`, `app/docs/BACKLOG.md:2537`
- **Cabe na origem?** Sim. O motor já tem a jornada julgada, a pausa, a decisão de HE e a porta que publica a base. A cura nasce nesses pontos e os leitores precisam receber o mesmo fato. O `!` das duas âncoras cobre o começo da cura. A propagação da nova geometria pela base, pela pontualidade e pelos leitores exige fechar o alcance com o chat, conforme o item 3 do aval. Mão única, com verificador e opus final. `x_aval.txt:1`, `app/ponto/motor_calculo_v2.py:1976`, `app/ponto/motor_calculo_v2.py:2738`, `CLAUDE.md:159`, `CLAUDE.md:173`

A cópia tem o hash no caminho informado, mas veio sem metadados Git. A identidade de `HEAD` e a condição de `main` ficam [nao verificado]. A pergunta antiga de desenho consta como **RESPONDIDA**. `app/docs/RELATO.md:10020`, `app/docs/RELATO.md:10021`

## 2. Mecanismo dos dois casos

**Folga trabalhada.** O laço julga a folga pelo vínculo ou pelo previsto semanal, carimba a resposta pela entrada e calcula o par com os intervalos entregues pelo pareador. A função do aval age depois, se há trabalhado, se o dia é folga ou feriado, se a janela vale, se o previsto é exatamente zero e se o dia carece de autorização. Para folga de colaborador conhecido, exige escala certa. Há uma liberação específica para folga em feriado elegível, conforme ciclo, leitura bem-sucedida da decisão e ausência de `nao`. `app/ponto/motor_calculo_v2.py:2729`, `app/ponto/motor_calculo_v2.py:2742`, `app/ponto/motor_calculo_v2.py:1612`, `app/ponto/motor_calculo_v2.py:1637`, `app/ponto/motor_calculo_v2.py:1651`

- Soma o trabalhado líquido em `minutos_fora_janela`. Escreve `minutos_base_da_he=None` e `saida_da_base_da_he=None`, o que faz o leitor da base cair no trabalhado, agora zero. `app/ponto/motor_calculo_v2.py:1655`, `app/ponto/motor_calculo_v2.py:281`
- Zera `minutos_trabalhados`, `minutos_noturnos_relogio`, `minutos_noturnos_legais`, `minutos_extra`, `minutos_extra_50`, `minutos_extra_100`, `minutos_extra_100_feriado`, `minutos_extra_50_noturna`, `minutos_extra_100_noturna` e `minutos_intrajornada_indenizada`. O bloco deixa intactos `intra_descontada`, `intervalos_do_motor`, as duas batidas cruas, `efetivo_entrada`, os campos de pontualidade e o booleano `hora_extra_100`. `app/ponto/motor_calculo_v2.py:1659`, `app/ponto/motor_calculo_v2.py:1670`, `app/ponto/motor_calculo_v2.py:215`, `app/ponto/motor_calculo_v2.py:234`
- Colapsa `efetivo_saida` em `efetivo_entrada` e publica alerta e pendência com dia, hora e minutos. O oráculo ainda lê os minutos fora e o carimbo de intervalos, mas rejeita o segmento pela geometria. Depois reinsere o dia bloqueado no universo de rubricas com trabalhado zero. O laço do motor ainda classifica o período como folga trabalhada. `app/ponto/motor_calculo_v2.py:1664`, `app/ponto/motor_calculo_v2.py:2752`, `app/ponto/calculador/alimentacao.py:107`, `app/ponto/calculador/alimentacao.py:125`, `app/ponto/calculador/alimentacao.py:132`, `app/ponto/calculador/alimentacao.py:541`

**Entrada antecipada.** `_janela_do_dia` resolve cadastro, vigência, marcos, dia e autorização. `_entrada_efetiva` chama a regra pura e recebe a ponta, a sobra e o sinal de teto. O limite é o marco deslocado pela extra declarada. Até o piso passa a batida real. Acima do piso a sobra deixa a duração e entra em `minutos_fora_janela`. Acima do teto a mesma sobra também entra em Cadastro × Realidade. `nao` tem o efeito numérico da falta de autorização. `app/ponto/motor_calculo_v2.py:1830`, `app/ponto/motor_calculo_v2.py:1875`, `app/ponto/janela_he.py:107`, `app/ponto/janela_he.py:126`, `app/ponto/motor_calculo_v2.py:1894`

- `entrada` e `saida` cruas ficam no período. `efetivo_entrada` sobe ao limite, `efetivo_saida` vem da regra de saída, e `intervalos_do_motor` recebe a interseção com o par efetivo. A entrada deslocada encurta o trabalhado e o noturno de relógio e legal, pode alterar a pausa descontada e a intra indenizada, e já é a ponta inicial da base da HE. Em par com cauda preservada a base termina em `saida_da_base_da_he`. No Partido, a base diária ainda soma o próprio trabalhado, com ganho noturno separado na régua legal. `app/ponto/motor_calculo_v2.py:2093`, `app/ponto/motor_calculo_v2.py:2134`, `app/ponto/motor_calculo_v2.py:3053`, `app/ponto/motor_calculo_v2.py:3081`, `app/ponto/motor_calculo_v2.py:3198`, `app/ponto/motor_calculo_v2.py:3250`, `app/ponto/motor_calculo_v2.py:3421`, `app/ponto/motor_calculo_v2.py:3509`
- Há dois efeitos distintos na pontualidade. O julgamento pelas pontas usa os marcos e a tolerância. O teto diário soma `trabalhado + fora_janela`, de modo que a antecipação **já pode reduzir o teto** hoje. Exemplo deduzido do código, para previsto de 360, base de 330 e entrada adiantada em 30, o teto atual é zero. Trocar 30 de coluna mantém esse zero. O RED precisa exigir os 30 de saída antecipada no exemplo, sem reintroduzir a antecipação pelo teto. `app/ponto/motor_calculo_v2.py:1326`, `app/ponto/motor_calculo_v2.py:1334`, `app/ponto/motor_calculo_v2.py:2265`, `app/docs/LEIS.md:113`, `app/docs/LEIS.md:117`, `x_aval.txt:1`

## 3. Censo de escritores e leitores

### Escritores

- app/ponto/janela_he.py:107 (devolve o instante de entrada da regra atual, a sobra e o sinal de teto)
- app/ponto/motor_calculo_v2.py:1875 (aplica autorização, chama a régua da entrada e publica a ocorrência acima do teto)
- app/ponto/motor_calculo_v2.py:1935 (resolve a saída, inclusive a saída própria da base da HE)
- app/ponto/motor_calculo_v2.py:1965 (entrega as pontas do par após uma leitura da janela e limita o marco da base à geometria do par)
- app/ponto/motor_calculo_v2.py:1976 (escreve juntos os minutos e o instante da base)
- app/ponto/motor_calculo_v2.py:2093 (carimba as pontas efetivas e a lista de intervalos)
- app/ponto/motor_calculo_v2.py:1123 (escreve noturno de relógio e legal com a mesma régua)
- app/ponto/motor_calculo_v2.py:3083 (escreve pausa descontada, intra, trabalhado, base e fora da janela no 12x36, também reutilizado por Plantão e Intermitente)
- app/ponto/motor_calculo_v2.py:3203 (escreve geometria, trabalhado, fora da janela e noturno no Partido)
- app/ponto/motor_calculo_v2.py:3537 (escreve pausa, intra, trabalhado, base, fora da janela e noturno no Comercial)
- app/ponto/motor_calculo_v2.py:1655 (sobrescreve os campos do bloqueio integral e publica os minutos para a Gestão)
- app/ponto/motor_calculo_v2.py:1138 (escreve os subconjuntos noturnos de HE)
- app/ponto/motor_calculo_v2.py:2002 (escreve dobra de feriado, seus subconjuntos e o booleano)
- app/ponto/motor_calculo_v2.py:3158 (escreve HE por par no 12x36)
- app/ponto/motor_calculo_v2.py:3242 (zera a HE provisória para reapurar pelo dia no Partido)
- app/ponto/motor_calculo_v2.py:3291 (escreve intra indenizada do vão no Partido)
- app/ponto/motor_calculo_v2.py:3438 (escreve HE diária do Partido, com ramo semanal a partir de 3446)
- app/ponto/motor_calculo_v2.py:3624 (recolhe a base e zera a HE provisória do Comercial antes da reapuração diária e semanal)
- app/ponto/motor_calculo_v2.py:1334 (aplica o teto diário da pontualidade sobre as rubricas já julgadas)
- app/ponto/motor_calculo_v2.py:2847 (escreve o crédito de pares fechados no período aberto, incluindo fora da janela e base)
- app/ponto/motor_calculo_v2.py:2944 (acumula o reflexo de HE no DSR, reapurado no Comercial em 3793)
- app/ponto/motor_calculo_v2.py:3013 (publica as listas da janela no resultado)
- app/ponto/calculador/periodo.py:759 (na releitura por período, lê a base e reescreve trabalhado, pausa, intra, noturno e HE no objeto fornecido)
- app/ponto/services/fechamento.py:423 (compõe fatias, listas e mapa do dia julgado)
- app/ponto/services/fechamento.py:1188 (compõe o mensal, com promoção de feriado, folga, HE e ajuste de noturno em 1195–1218)
- app/ponto/services/fechamento.py:1349 (transfere o reflexo de DSR ao mensal)
- app/ponto/services/dia_pago.py:197 (agrega o DiaPago `motor`, incluindo os caminhos de folga e feriado em 238–283)
- app/ponto/services/dia_pago.py:354 (aplica as rubricas do oráculo pela mesma porta de lavratura)
- app/ponto/services/fechamento.py:1440 (chama a lavratura do motor e, a partir de 1473, a do oráculo)
- app/ponto/portas/he.py:45 (escritor da decisão e da trilha que os apuradores leem)

### Leitores

- app/ponto/motor_calculo_v2.py:281 (lê a base da HE ou o trabalhado quando a base está ausente)
- app/ponto/motor_calculo_v2.py:316 (soma trabalhado normal e folga por caminhos próprios, e noturno de ambas as listas a partir de 324)
- app/ponto/motor_calculo_v2.py:1334 (lê trabalhado e fora da janela para a pontualidade)
- app/ponto/motor_calculo_v2.py:3250 (lê trabalhado direto no Partido, inclusive no ramo de ganho noturno legal em 3421)
- app/ponto/motor_calculo_v2.py:3624 (lê a base para HE diária e banco semanal do Comercial)
- app/ponto/motor_calculo_v2.py:2866 (lê presença pelo dia dos períodos normais para DSR)
- app/ponto/motor_calculo_v2.py:2929 (lê HE50 e HE100 para o reflexo, deduzindo a dobra de feriado)
- app/ponto/calculador/alimentacao.py:87 (lê dia, bloqueio, pontas, fora da janela, intervalos e split da HE)
- app/ponto/calculador/alimentacao.py:132 (distingue par bloqueado de par invertido e descarta ambos como segmentos)
- app/ponto/calculador/alimentacao.py:145 (lê pausa descontada e publica os segmentos do trabalho e da base)
- app/ponto/calculador/alimentacao.py:518 (entrega esses segmentos ao núcleo e repassa base, pausa e pontualidade às rubricas em 596–607)
- app/ponto/calculador/alimentacao.py:374 (lê a partição da folga para as rubricas do oráculo)
- app/ponto/calculador/regras.py:398 (particiona folga certa, feriado e folga sem escala certa)
- app/ponto/calculador/regras.py:710 (lê trabalhado e pauta da base para HE, intervalo e rubricas)
- app/ponto/services/dia_pago.py:583 (soma o dinheiro lavrado por competência, versão e recorte)
- app/ponto/services/espelho.py:54 (soma os períodos, inclusive noturno de relógio e legal)
- app/ponto/janela_he.py:203 (lê as diferenças entre batidas cruas e pontas efetivas para confirmar o recorte visível)
- app/ponto/services/espelho.py:740 (lê recortes, relato de teto e bloqueio do dia para exibir as pontas de HE)
- app/relatorios/pdf_espelho.py:537 (lê o noturno do período no espelho em PDF)
- app/relatorios/cartao_pela_celula.py:133 (lê a lavra para o cartão, com total de noturno em 166)
- app/ponto/services/he_pendente_lavrado.py:58 (lê os minutos por dia e transporta as pontas do espelho ao retrato em 99–107)
- app/ponto/services/gestao_he.py:69 (lê o estado por dia, consome as pontas do retrato e distingue pendente e decidido em 145–165 e 299–309)
- app/folha/porta_export.py:155 (lê as pendências da janela para a porta da folha)
- app/folha/porta_export.py:249 (confere o noturno entre espelho, fechamento e lavra)
- app/folha/views.py:181 (pede o mensal em memória para gerar o TXT)
- app/folha/export.py:453 (lê HE50, HE100, feriado, folga, adicional noturno, intra e pontualidade como eventos próprios)
- app/folha/export.py:843 (mapeia o evento à rubrica cadastrada e monta a linha do TXT)

**Mesmo efeito provado fora das duas âncoras.** `app/ponto/motor_calculo_v2.py:1948` devolve o **marco como saída efetiva** quando a regra manda recortar e a preservação da cauda fica fora do ramo. O início e o fim entram na mesma subtração para trabalho, no mesmo recorte de pausa e no mesmo escritor do noturno. Uma saída recortada que contém trecho noturno perde esse trecho pelo mesmo mecanismo que uma entrada recortada. `app/ponto/janela_he.py:195`, `app/ponto/motor_calculo_v2.py:1948`, `app/ponto/motor_calculo_v2.py:3057`, `app/ponto/motor_calculo_v2.py:3061`, `app/ponto/motor_calculo_v2.py:3101`

**Parecem o mesmo efeito.** Em `1947` o marco é só da HE, pois `s` continua na batida. Em `3851` há outra chamada à entrada, mas seu resultado vai à pontualidade depois que o período e o noturno já foram escritos. Em `2847` o aberto recebe crédito de pares fechados, sem receber o noturno deles. É outro caminho e outro objeto. `app/ponto/motor_calculo_v2.py:1947`, `app/ponto/motor_calculo_v2.py:3845`, `app/ponto/motor_calculo_v2.py:2857`, `app/docs/RELATO.md:10020`

## 4–5. Desenho mínimo e convivência das duas pontas

1. **Publicar trabalho e base de HE no mesmo par.** Conservar `e, s` do trabalho e resolver `e_he, s_he` pelos mesmos limites que a janela retorna hoje. Medir o líquido de cada faixa uma vez, descontando nela apenas a pausa julgada que a intercepta. Usar a porta de `minutos_base_da_he` e `saida_da_base_da_he` já existente. Proposta sem campo novo: ampliar o valor **em memória** do segundo campo para aceitar o par de instantes quando a entrada também tiver limite próprio. O formato existente de instante único continua representando só a saída. A porta e os leitores diretos precisam aceitar ambos de forma atômica. Só guardar a quantidade e reconstruir a entrada por subtração perde a posição da pausa e a âncora do split. `app/ponto/motor_calculo_v2.py:1944`, `app/ponto/motor_calculo_v2.py:1976`, `app/ponto/motor_calculo_v2.py:3063`, `app/ponto/motor_calculo_v2.py:1138`, `app/ponto/calculador/alimentacao.py:169`
2. **Folga comum recusada ou pendente.** Preservar o par efetivo, o trabalhado factual, a pausa e os dois campos de noturno. Publicar base de HE vazia, HE50/HE100 e seus splits a zero, e a mesma pendência integral de hoje. O **100% da folga também precisa ler a base elegível**. Se receber o trabalhado restaurado diretamente, nasce a rubrica `folga_trabalhada_diurna` de 100%, ainda que todos os `minutos_extra_*` estejam zerados. O mesmo vale para a partição do oráculo e a lavra do dia. Nesta fatia, a indenização mantém o resultado do bloqueio atual. O segmento de trabalho chega inteiro ao oráculo e só o segmento de HE é vazio. O laço de presença e a soma de HE para DSR conservam a classificação de folga. `x_aval.txt:1`, `app/docs/PROMPTS.md:299`, `app/ponto/motor_calculo_v2.py:1655`, `app/ponto/motor_calculo_v2.py:2752`, `app/ponto/motor_calculo_v2.py:2866`, `app/ponto/motor_calculo_v2.py:2929`, `app/ponto/services/fechamento.py:1216`, `app/ponto/services/dia_pago.py:249`, `app/ponto/calculador/alimentacao.py:374`, `app/folha/export.py:458`
3. **Entrada, em turno que cruza ou que fica no dia.** Em par aceito, a batida real volta a ser a entrada de trabalho quando hoje é recortada. O limite calculado vira a entrada da base. Dentro do piso vale a batida também para a base. Acima do piso a sobra continua classificável como HE pela Gestão. Acima do teto conserva-se também o sinal de cadastro, com o marco cru e os minutos que excederam a extra declarada. A extra de escala desloca o limite uma vez. Para a ponta de saída, conservar a resposta vigente da família e do dia, inclusive a saída após a meia-noite de turno que não cruza e os ramos que ainda recortam no próprio dia. A lei escrita da saída é mais ampla que o ramo que hoje a realiza. A correção dessa diferença de saída fica fora do valor da sonda da 11. `x_aval.txt:1`, `app/docs/LEIS.md:117`, `app/ponto/janela_he.py:126`, `app/ponto/janela_he.py:183`, `app/ponto/motor_calculo_v2.py:1844`, `app/ponto/motor_calculo_v2.py:1935`, `app/ponto/motor_calculo_v2.py:1948`, `app/ponto/motor_calculo_v2.py:3198`
4. **Pontualidade, base diária e splits.** O teto recebe a cobertura aplicável à pontualidade, com a antecipação recuperada fora dessa cobertura e sem somá-la de novo em `minutos_fora_janela`. A pendência usa o limite que o motor publicou, pois só comparar batida com ponta efetiva deixaria a entrada recuperada sem pendência visível. No Partido, o excesso diário/semanal e o ganho legal também passam a ler a base, inclusive seu noturno. Recuperar o noturno integral e deixar o ganho legal de `3424` lendo esse total faria a antecipação voltar como HE. O split da HE usa os dois limites da base e a pausa que cai nela. `app/ponto/motor_calculo_v2.py:1138`, `app/ponto/motor_calculo_v2.py:1334`, `app/ponto/motor_calculo_v2.py:3250`, `app/ponto/motor_calculo_v2.py:3421`, `app/ponto/motor_calculo_v2.py:3454`, `app/ponto/janela_he.py:203`, `app/ponto/services/espelho.py:746`, `app/ponto/calculador/alimentacao.py:596`
5. **Coexistência no par.** Calcular primeiro o intervalo efetivo de trabalho. Intersectá-lo com os dois limites de HE, usando o dia publicado pelo juiz para ancorar os marcos. Entrada depois do marco começa na própria batida. Saída antes do marco termina na própria batida. Uma entrada anterior e uma saída posterior podem elevar trabalho e noturno no mesmo par e deixar HE limitada ao miolo elegível. Se os limites se encontram ou invertem, a base é vazia. Se o par factual é válido, o oráculo ainda lê seu trabalho. Se a geometria factual é aberta ou inválida, vale a recusa do pareador. `app/docs/LEIS.md:119`, `app/ponto/motor_calculo_v2.py:1965`, `app/ponto/motor_calculo_v2.py:2629`, `app/ponto/calculador/alimentacao.py:127`, `app/ponto/calculador/alimentacao.py:169`
6. **Controles de classificação.** `autorizado` usa a via atual e libera as pontas para apuração. Folga sem escala certa conserva hora comum e noturno, sem o 100% de folga. Intermitente segue trabalho convocado e a régua do vínculo. Feriado usa a regra do ciclo, a exceção de folga em feriado e a precedência da recusa vigente onde já incide. A restauração do noturno na folga comum não aciona a promoção de feriado. A função de DSR do motor reflete HE elegível. O TXT leva o adicional noturno em rubrica própria, e eventual reflexo de adicional no Domínio pertence ao processamento externo, cujo valor fica [nao verificado]. `app/ponto/motor_calculo_v2.py:1627`, `app/ponto/motor_calculo_v2.py:1651`, `app/ponto/motor_calculo_v2.py:1881`, `app/ponto/motor_calculo_v2.py:2615`, `app/ponto/calculador/regras.py:398`, `app/folha/export.py:461`, `app/folha/export.py:467`

## 6. Vigência

**12/2026 é a primeira competência para a regra nova**, pela leitura do item 4 do aval. A 11 sai pelo caminho atual, com

[truncado em 20000 de 40687 caracteres]

## 17/12 15:11 · sessao cd445cd44d32 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: achado | proximo: RED de `_vespera` pela L-085, com controle D+1 | onde: app/ponto/turnos.py:1241

**A PAR saiu da fila e a cura p12 de `_vespera` ficou na candidata.** Na cópia, a guarda ainda bloqueia a véspera quando encontra turno aberto, e `if marcos_por_dia` ainda deixa um mapa vazio cair nos marcos do template. O segundo defeito é o que a decisão p11 mandou curar pela L-020 e pela L-085. A primeira fatia pode começar pelo juiz existente em `turnos.py`. Usei a cópia entregue para o hash solicitado. A ancestralidade Git está [nao verificado]. [app/ponto/turnos.py:1283](/home/ronald/codex_ws/0610cd2c89c9e261583cd773f35976cdfa9e2f74/app/ponto/turnos.py:1283), `app/docs/RELATO.md:2228`, `app/docs/RELATO.md:2237`, `app/docs/CORTES.md:688`.

## Escopo refeito

| Item da linha da obra | Estado na cópia e entrega da PAR | Destino |
|---|---|---|
| Instrumento AST e juiz do dia da batida | O instrumento pousou em `390a53c8`. A DIA-DA-BATIDA-JUIZ-UNICO pousou em `0747ffc92` e teve pousos posteriores. O próprio registro preserva a dívida `MOTOR-14`. O juiz está disponível em `ponto/turnos.py::turnos_do_colab`, registrado em `core/juizes.py`. | **Fecha por já feito** o instrumento e o trecho pousado da DIA. **Fica na obra** a migração dos leitores do motor. `app/docs/BACKLOG.md:1924`, `app/docs/BACKLOG.md:2539`, `app/docs/RELATO.md:479`, `app/core/juizes.py:216`, `app/ponto/turnos.py:1864`. |
| Fatia 1 PAR e `JUIZ-DO-PAR-DUAS-ENTRADAS` | O primeiro pouso `b3bf529e` foi parcial. A ficha antiga foi fechada na conciliação e o motor ainda chama `turnos_de_batidas` com alimentação própria. A geometria comum da matriz de 22 classes ficou na candidata da PAR. As divergências Q1 de col174 26/10 e col865 08/11 ficam como casos de aceitação. Reexecução dos dois casos [nao verificado]. | **Fecha por já feito** o pouso parcial e a ficha antiga. **Fica na obra** o resíduo de duas entradas. `app/docs/BACKLOG.md:913`, `app/docs/BACKLOG.md:2538`, `app/docs/RELATO.md:945`, `app/ponto/motor_calculo_v2.py:970`, `app/ponto/turnos.py:1958`. |
| `MOTOR-PASSA-O-TURNO-A-VOLTA` e os 573 dias | O motor ainda consulta `cumpriu_a_volta_do_intervalo` com dia civil e pontas de um período. O aval para passar o turno inteiro é anterior à PAR. O número 573 é histórico. Volume atual [nao verificado]. | **Fica na obra**, após o juiz entregar a geometria necessária ao caso. `app/docs/BACKLOG.md:951`, `app/docs/PROMPTS.md:1606`, `app/ponto/motor_calculo_v2.py:2370`. |
| col882 `TURNO-ABERTO-DIA-CHEIO` | O período aberto nasce sem minutos. Há crédito de pares fechados e guarda contra repetir entrada já paga. A ocorrência de col882 19/10 foi registrada na comp. 10. O crédito existente e o pouso geral de `V2-BUGS-DO-MOTOR` deixam a cura nominal [nao verificado]. | **Fica na obra** o RED pela porta real. **Lista do DP** para diferença confirmada na exportada. `app/ponto/motor_calculo_v2.py:2790`, `app/ponto/motor_calculo_v2.py:2836`, `app/ponto/motor_calculo_v2.py:3044`, `app/docs/BACKLOG.md:2289`, `app/docs/BACKLOG.md:3306`. |
| `_vespera`, cauda 07:32 e dois dias de oito batidas | A NOTURNO-A pôs a janela no dia que o juiz devolve. A RAMO2-HERANCA-VAO pousou com a exceção de cobertura. A cura p12 e a convergência entre dia civil, dia do par e chave E6 seguem pendentes. | **Fecha por já feito** a troca da âncora da janela e a cura de cobertura. **Fica na obra** corrigir o dia produzido na origem. `app/docs/BACKLOG.md:2129`, `app/docs/BACKLOG.md:2131`, `app/docs/BACKLOG.md:2351`, `app/docs/PROMPTS.md:2881`, `app/ponto/motor_calculo_v2.py:1715`, `app/ponto/motor_calculo_v2.py:2666`. |
| `F7g`, `F10h` e `N-PRORROG` | O aval do F7g já responde que pausa fechada pelo pareador compõe uma jornada e que a cauda 05:30–07:00 é prorrogação no caso aprovado. Os testes ainda registram os pinos de geometria. A indenização da pausa gozada do F10h tem obra própria na família INTERVALO. | **Fica na obra** a geometria da jornada e a prorrogação por essa geometria. **Volta ao chat** se a cura exigir alcance além do aval do sítio. A indenização do F10h segue na dona registrada. `app/docs/PROMPTS.md:1937`, `app/docs/PROMPTS.md:1938`, `app/docs/PROMPTS.md:2956`, `app/docs/BACKLOG.md:2140`, `app/ponto/tests/test_o280_bateria_da_lei.py:1666`, `app/ponto/tests/test_o280_bateria_da_lei.py:1915`. |
| `B-SPLIT`, Partido `:3012x:2446` e `ESMERIL-ORACULO-NOTURNA` | `he_noturna` já é compartilhada. O motor ainda escolhe as pontas a partir do período e da base da HE, e o Partido ainda tem caminho próprio de geometria e pontualidade. O aval do ESMERIL pede a mesma entrada julgada nos dois lados e certificação de col865 12/10 com o DP. | **Fecha por já feito** a extração da função comum. **Fica na obra** unificar a entrada e os leitores sobreviventes. Resultado de col865 com DP [nao verificado]. `app/docs/PROMPTS.md:1943`, `app/docs/BACKLOG.md:2536`, `app/docs/BACKLOG.md:2538`, `app/ponto/motor_calculo_v2.py:610`, `app/ponto/motor_calculo_v2.py:1127`, `app/ponto/motor_calculo_v2.py:2446`, `app/ponto/calculador/regras.py:923`. |
| `dia_pago._dia_de`, derivador do par e feriado na virada | A lavra e a porta de exportação já recebem `ResultadoMes.dia_da_jornada`. `_dia_de` ainda usa o dia civil quando falta a chave. O 12x36 e o Comercial já recebem o dia publicado na apuração mensal. A pergunta de fronteira do feriado segue cadastrada em `SEM_JUIZ`. A equivalência exata com o nome antigo `_dia_da_jornada_do_par` está [nao verificado]. | **Fecha por já feito** a passagem do mapa à lavra, FT e porta. **Fica na obra** a fonte do mapa e a prova de feriado pela L-085. `app/ponto/services/dia_pago.py:109`, `app/ponto/services/dia_pago.py:249`, `app/ponto/services/fechamento.py:1442`, `app/folha/porta_export.py:106`, `app/ponto/motor_calculo_v2.py:3107`, `app/ponto/motor_calculo_v2.py:3559`, `app/core/juizes.py:370`. |
| Complemento col174 14/11 e contraprovas col922/col1010 | A célula congelada de col174 declara 21:00/02:00/03:00/05:00. O laudo encaminha a diferença cadastro × realidade ao admin e conserva a divergência motor × juiz com o mesmo cadastro. Para col1010, o motivo registrado é «Espúria / engano». A ficha R1 registra col922 liberado e col1010 nominal ao DP. | **Fica na obra** a divergência estrutural e o controle de retorno real. **Lista do DP** para o pendente nominal e eventual diferença histórica. O acerto de CADASTRO/BATIDA segue pela lista do admin. `app/docs/BACKLOG.md:2131`, `app/docs/BACKLOG.md:2316`, `app/docs/BACKLOG.md:2538`, `app/docs/LEIS.md:124`. |
| Complementos E6/Espelho, col841, R10–11/R29–30/R66, R56/R69 e EV-NA-BRECHA | O E6 ainda calcula suas horas a partir de timestamps e carrega `turnos_do_colab` por outra via. O espelho já agrupa períodos pelo dia que o motor publicou. Os 11 dias, col841 e os 62 dias/23 colabs/300,5 h são evidência registrada para conferir a chave. Os 14.160 dias sem identidade seguem sem veredito. | **Fica na obra** a chave estrutural. Valores devidos por colab e rubrica [nao verificado]. `app/docs/BACKLOG.md:834`, `app/docs/BACKLOG.md:2131`, `app/docs/BACKLOG.md:2538`, `app/ponto/management/commands/e6_oraculo.py:150`, `app/ponto/services/espelho.py:365`. |
| C9, HE por jornada e 13 cortes pelo teto | A candidata que juntava essas entregas encerrou. O corte por teto ainda aparece no pareador. A medida mostra 13 jornadas em 7 colabs cortadas, com o devido por rubrica [nao verificado]. | **Lista do DP** com os casos e a falta de medida. **Volta ao chat** para decidir o apurador por jornada e qualquer retomada do C9. `app/docs/CORTES.md:688`, `app/docs/CORTES.md:689`, `app/ponto/turnos.py:1453`, `x_medida_comp11.md`, itens 4 e 6. |

## Caso D+1 da comp. 11

O raspado mostra **col516, col727 e col37**, três jornadas com par presente em **D+1** na main, atribuído a **D** pela sonda, e **+659,50 min de adicional noturno na sonda**. O mecanismo provável é a janela receber D+1 do mapa por entrada, ou da data civil quando a chave falta. Ela busca os marcos e a decisão de HE daquele dia, recorta as pontas e entrega `e, s` ao cálculo de noturno. Se a interseção noturna ficar vazia, o resultado é zero. O dia que a janela lê em `:1719` pode divergir do `data_jornada` publicado em `:2744`, que passa pela cobertura, virada e herança. Qual caminho ocorreu em cada nominal, as pontas efetivas e a decisão lida em D+1 estão [nao verificado]. `x_medida_comp11.md`, item 1, referências `x_2_diferencas.txt:80`, `:91`, `:174`; `app/ponto/motor_calculo_v2.py:1039`, `:1719`, `:1830`, `:1969`, `:2663`, `:2744`, `:3101`.

**RED pela L-085.** Montar um plantão que começa em D e tem retorno de pausa e saída na madrugada de D+1. Fixar os marcos de D e D+1 e escolhas de HE distintas nos dois dias, para o teste acusar qual chave foi usada. Cobrar **um dono D** no juiz, na janela, no período publicado e na lavra. O gabarito do adicional vem das pontas e da pausa comprovada com a régua do caso. O controle oposto é uma jornada realmente nova em D+1, inclusive em troca confirmada de vínculo pela L-132. A reprodução nominal dos três casos depende de insumos individuais [nao verificado]. `app/docs/LEIS.md:85`, `:117`, `:119`, `:138`, `:155`; `app/ponto/tests/test_o93_dia_da_jornada.py:74`, `:86`; `x_medida_comp11.md`, item 1.

## Avais do motor e ordem

| Sítios | Alcance do `!` |
|---|---|
| Os **13 históricos** `:626 :734 :735 :1054 :1399 :1485 :2306 :2346 :2371 :2451 :2453 :2463 :2663` | O encaixe de 06/12 os registrou no escopo de par/dia, atas, janela, grade e pontualidade. `:2371` também tem o aval específico de passar o turno. A pontualidade tem aval próprio da INTERVALO. Os avais do comboio para dia e C9 eram vinculados àquelas obras. `app/docs/RELATO.md:936`, `app/docs/PROMPTS.md:1606`, `:1941`, `:3606`, `:3609`, `:3672`, `:3673`, `:3675`. |
| Âncora `:1039–1054` e `:1719` | `!` expresso da NOTURNO-A para a âncora da janela, já pousada. O caso D+1 entra pela origem do dia que ela recebe. `app/docs/PROMPTS.md:2867`, `:2881`, `app/docs/BACKLOG.md:2129`, `app/ponto/motor_calculo_v2.py:1719`. |
| Publicação `:2663–2690` | `!` escrito com condição expressa de pouso do comboio. Como a PAR encerrou, a construção nesse trecho volta ao chat para revalidar a condição. Leitura e RED estão escritos no próprio aval. `app/docs/PROMPTS.md:3787`, `app/docs/CORTES.md:688`. |
| Herança `:2691` | Segue com `VAO-DA-JORNADA-JUIZ`. A troca ou remoção da herança depende desse dono. A fatia de `_vespera` pode provar a atribuição com a herança atual. `app/docs/PROMPTS.md:3497`, `:3609`, `:3787`, `app/docs/BACKLOG.md:2396`, `app/ponto/motor_calculo_v2.py:2691`. |
| Crédito do aberto, folga e entrada | O crédito de **noturno** no aberto tem aval da NOTURNO-NAO-APURADO. A fatia nova dessa obra tem `!` em `motor_calculo_v2.py:1594` e `janela_he.py:107`, mais o mesmo efeito demonstrado. Esses avais deixam o pertencimento D+1 com MOTOR-LE-O-TURNO. Para uma mudança no pagamento do **dia cheio** de col882, a ficha específica diz que nenhum aval foi pedido. `app/docs/PROMPTS.md:2838`, `app/docs/BACKLOG.md:3306`, `x_aval.txt:1`, itens 3 e 5. |
| Sítios adicionais para nova geometria, prorrogação/split e feriado | Há aval de objetivo para o juiz único e para o ESMERIL, e avais específicos já consumidos em prorrogação da pausa e na dobra. `!` literal adicional para trocar nesses sítios a fonte da geometria ou ampliar rubricas [nao verificado]. Se o RED exigir esse alcance, **volta ao chat** com linha e efeito. `app/docs/PROMPTS.md:1759`, `:1941`, `:1943`, `:3606`, `app/docs/BACKLOG.md:2141`, `app/ponto/motor_calculo_v2.py:970`, `:1127`, `:3107`. |

A fila vigente põe **INTERVALO antes de MOTOR-LE-O-TURNO**. A INTERVALO já teve o controle **540/0/540** confirmado nos dois sentidos da virada e o c51 entrou na fila. O aval novo de **NOTURNO-NAO-APURADO** separa folga e entrada do D+1. **Proponho preparar em paralelo os REDs em leitura, deixar a INTERVALO seguir na fila e serializar as escritas no motor.** A ordem relativa de pouso entre INTERVALO e a fatia nova de NOTURNO está [nao verificado]. `app/docs/BACKLOG.md:9`, `app/docs/CORTES.md:689`, `app/docs/RELATO.md:9060`, `:9062`, `x_aval.txt:1`, itens 3–5.

## Primeira fatia e censo

**Menor fatia proposta: `_vespera` com batidas vigentes**, pela porta real do juiz e pelos leitores abaixo. O RED D+1 entra como prova de propagação. Se o juiz passar a devolver D e o motor continuar em D+1, o RED localiza a próxima mudança em `:1039–1054` ou `:2663–2690` para conferência do aval. A entrega prevista é medida da classe e DIFF 10+11 por dono e rubrica, com diferenças da exportada na Pauta DP. DIFF novo [nao verificado]. `app/docs/BACKLOG.md:2131`, `:2538`, `app/docs/PROMPTS.md:3787`, `app/ponto/motor_calculo_v2.py:1039`, `:2663`.

| Papel | Escritor ou leitor no caminho da fatia |
|---|---|
| Universo e autoria do dia | `batidas_apuraveis` filtra retratadas. A porta humana registra o motivo na trilha. `parear_turnos::_vespera` fornece as bordas a `_data_do_turno`, e `_mk` emite `Turno.data_turno`. `turnos_do_colab` usa a carga histórica e o pareamento por segmento. `app/ponto/turnos.py:2992`, `:1241`, `:255`, `:319`, `:1864`, `:1958`, `app/ponto/services/retratar_humano.py:159`. |
| Leitores diretos do pareamento | `turnos_do_colab`, a entrada em memória `turnos_de_batidas`, a consulta de turno aberto e o caminho de dia por PK. Fora desse caminho financeiro, há chamadas diretas em fila por causa, turno órfão, diagnóstico de escala, piso de intervalo, lastro, defesa, semana do posto, meio período e reconciliação. `app/ponto/turnos.py:1544`, `:1958`, `:2310`, `:3224`, `app/chamados/services/fila_por_causa.py:197`, `app/ponto/utils_turno_orfao.py:31`, `app/ponto/services/diagnostico_escala.py:144`, `app/ponto/services/piso_intervalo.py:48`, `app/ponto/services/lastro.py:317`, `app/escala/regua_defesa.py:153`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`, `app/ponto/management/commands/reconciliar_fantasmas.py:96`. |
| Publicações e leitores financeiros | O motor produz o mapa por entrada e publica `dia_da_jornada`. Fechamento apura por fatia e compõe os mapas. `dia_pago.lavrar` agrupa períodos e FT e grava `DiaPago`. A janela, a classificação de folga e feriado, o DSR, a porta de exportação e o espelho leem essas respostas. `app/ponto/motor_calculo_v2.py:987`, `:1719`, `:2731`, `:2744`, `:2932`, `:3011`, `:3107`, `app/ponto/services/fechamento.py:413`, `:434`, `:1442`, `app/ponto/services/dia_pago.py:198`, `:250`, `:395`, `app/folha/porta_export.py:106`, `app/ponto/services/espelho.py:365`. |
| Projeções e contraprovas | A grade lê o realizado por turno, `recompute_turnos` materializa `data_turno`, e o E6 serve de contraprova com a chave que hoje nasce dos timestamps. `app/ponto/turnos.py:690`, `:778`, `app/escala/utils.py:1586`, `app/ponto/nucleo.py:40`, `app/ponto/nucleo.py:54`, `app/ponto/management/commands/e6_oraculo.py:150`. |

| RED ou controle | Resposta pela regra |
|---|---|
| p11/p12, D sem célula e D+1 com célula | A falta de DNA de D no mapa alimentado preserva o dia D+1 do par de 295 min, sem puxá-lo pelo template. Gabarito registrado do caso de 12x36: **17,35 h**. `app/docs/LEIS.md:71`, `:119`, `app/docs/RELATO.md:2223`, `:2228`, `:2237`. |
| Retorno real na madrugada, com pausa batida e véspera aberta | O retorno comprovado fica em D. A pausa batida sai do trabalhado e do noturno. Conferir a classe de col922 28–29/10 e a cauda de 29/07/O93. Pontas nominais completas [nao verificado]. `app/docs/LEIS.md:82`, `:119`, `app/docs/PROMPTS.md:3038`, `app/docs/BACKLOG.md:2131`, `app/ponto/tests/test_o93_dia_da_jornada.py:86`. |
| Saída retratada por engano e período anterior aberto | Col1010 vai para BATIDA/admin pelo motivo registrado. A marca original fica preservada na trilha e fora do universo vigente. Entrada aberta sozinha fornece zero minutos e zero fim para herança. Pares efetivamente fechados conservam seu parcial. `app/docs/BACKLOG.md:2131`, `:2316`, `app/ponto/turnos.py:2992`, `app/ponto/motor_calculo_v2.py:2695`, `app/ponto/calculador/nucleo.py:52`. |
| Jornada nova, virada de vínculo e col174 com cadastro congelado | Jornada nova fica em D+1. Na virada da L-132, **240 min em D e 300 em D+1**, com alerta de interjornada pelo caminho existente. Para col174 14/11, cobrar concordância entre juiz e motor com a mesma célula. A divergência do cadastro com o ocorrido segue ao admin. `app/docs/LEIS.md:119`, `:124`, `:155`, `app/docs/BACKLOG.md:2538`. |

**Perguntas novas de lei da primeira fatia: zero.** L-020, L-032, L-085, L-099, L-132 e o aval V3 da retratação respondem aos controles. Para os três nominais da comp. 11, faltam fatos da apuração. Para `:2663–2690` e `:2691`, a pendência é de `!`. `app/docs/LEIS.md:71`, `:82`, `:119`, `:124`, `:155`, `app/docs/PROMPTS.md:3038`, `:3609`, `:3787`, `x_medida_comp11.md`, item 1.

## 17/12 15:10 · sessao 672f025e0e53 · LASTRO-PARTE-2-FILA-OPUS · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: corrigir a frase de sobras e testar os dois casos | onde: app/ponto/services/dia_do_colab.py:154

## BLOQUEIO

1. **A frase pode chamar de órfã a mesma batida que acendeu um marco.** Contraexemplo rastreado no produtor: DNA com `07:00` e `19:30`, régua com coluna só para `07:00`, entrada casada às `07:02` e uma sobra às `19:10`. Para o marco sem coluna, o cartório procura uma hora próxima entre as próprias órfãs e acende `19:30` com a luz `19:10`. A ata conserva `19:10` em `orfas`. A c3 publica duas batidas nos marcos e ainda afirma que uma batida “não casou com marco nenhum”. A base calava essa afirmação quando havia lâmpada acesa. A grade também põe em `orfas` batidas que casaram no alinhamento, mas perderam a coluna na projeção. A frase precisa preservar o significado de **sobra lavrada**. `app/ponto/services/cartorio.py:658`, `app/ponto/services/cartorio.py:687`, `app/ponto/services/cartorio.py:780`, `app/escala/utils.py:1849`, `app/escala/utils.py:1862`, `app/ponto/services/dia_do_colab.py:148`, anexo `x_1_diff.patch`, hunk de `_veredito_do_dia`.
2. **A frase perde a contagem que a ata antiga já declara.** `n_orfas` é uma forma legada de registrar sobras. O leitor da grade reconhece esse campo sozinho e conserva a multiplicidade, com hora desconhecida. Para uma ata agregada com `n_orfas=1`, sem `orfas` e sem lâmpada acesa, com uma batida civil, a base dizia uma órfã e a c3 cala mesmo com a contagem lavrada. Quando faltam **todos** os campos de sobras, o silêncio atende ao brief. O teste da véspera cobre lista vazia e chave ausente, ambos sem `n_orfas`. `app/escala/services/leitor_celula.py:242`, `app/escala/services/leitor_celula.py:247`, `app/escala/services/leitor_celula.py:267`, `app/ponto/services/dia_do_colab.py:154`, `app/api/tests/test_dia_do_colab.py:227`, anexo `x_1_diff.patch`, hunk de `_veredito_do_dia`.

## FILA

1. **Pendente vira falta e a frase pode deixar uma prevista sem parcela.** `acesa=None`, inclusive com `pendente=True`, sai como `bateu=false` e entra em `Faltou`. A pauta exige `False` explícito. Marco do DNA sem lâmpada sai com `bateu=null`, entra no total e fica fora da frase. A fixture fecha `5 = 1 batida + 1 dispensa + 2 faltas + 1 sem lâmpada`; a última parcela só aparece no JSON. A busca por hora também pode ocultar outra ocorrência prevista no mesmo minuto. `app/ponto/services/cartorio.py:970`, `app/ponto/services/lastro.py:401`, `app/ponto/services/dia_do_colab.py:32`, `app/ponto/services/dia_do_colab.py:148`, `app/pautas/services.py:462`, `app/api/tests/test_dia_do_colab.py:156`.
2. **Lâmpada acesa sem hora ou sem carimbo continua ambígua.** `acesa=True` sem luz nem carimbo dá `(true, batida, null)`. Uma isenção antiga sem carimbo e com luz na hora planejada dá `(true, batida, HH:MM)`. O produtor documenta a ambiguidade e tem fixture para acesa sem hora. Passar `None` evita publicar a hora planejada como marcação, mas o rótulo ainda afirma “batida”. No lastro nominal, julgamento e nota passam `hora` e usam esse fallback. Na ponta sem par, ambos passam `None` e a nota pode dizer apenas “consta acesa na ata”. `app/ponto/tests/test_t40_ata_lampadas.py:10`, `app/ponto/services/cartorio.py:612`, `app/ponto/services/lastro.py:331`, `app/ponto/services/lastro.py:350`, `app/ponto/services/lastro.py:394`, `app/ponto/services/lastro.py:413`, `app/ponto/services/lastro.py:424`.
3. **O diagnóstico ainda rederiva `tipo_trocado` pela primeira batida do minuto.** Duas ocorrências com tipos diferentes podem produzir a ação para a ocorrência errada. A ata já pode trazer `tipo_real` e o juiz de batida publica `tipo_divergente`. Em ata antiga sem `tipo_real`, a identidade só pelo minuto fica [nao verificado]. `app/ponto/services/diagnostico_escala.py:168`, `app/ponto/services/cartorio.py:744`, `app/ponto/juiz_batida.py:109`.
4. **A lista civil e a ata da jornada medem conjuntos diferentes.** Uma saída real `00:00` pode aparecer em `marcou_as` na véspera, na lista civil do dia seguinte e no diagnóstico da véspera. A lista civil também perde frações depois de `23:59:59`. Se a grade guarda uma sobra na linha do turno, a frase daquela linha pode contá-la com a batida fora da sua lista civil. A grade atribui sobras durante o alinhamento e coloca marcas ainda não consumidas na linha civil. Após retratação, as listas apuráveis excluem a batida, mas a lâmpada ainda pode dizer `bateu=true` enquanto a ata anterior for lida. A porta agenda a relavra. Publicar uma sobra antiga como batida atual é outra manifestação do bloqueio 1. `app/ponto/services/dia_do_colab.py:55`, `app/ponto/services/diagnostico_escala.py:140`, `app/escala/utils.py:1898`, `app/escala/utils.py:1958`, `app/ponto/turnos.py:3014`, `app/ponto/registro_batida.py:377`.
5. **Outros leitores conservam sentidos diferentes de `luz` e de presença.** A grade admite `luz` como fallback de `acesa` ausente e transporta o carimbo de isenção junto da hora sintética. A conferência de resposta e a materialização consultam a luz sem esse filtro. A contagem de batidas do status exclui isenção e dispensa, enquanto a conta correspondente do cartório exclui só dispensa. `app/ponto/marcos.py:20`, `app/escala/services/leitor_celula.py:177`, `app/escala/services/leitor_celula.py:199`, `app/chamados/juizes.py:1573`, `app/chamados/services/materializacao.py:471`, `app/ponto/status_dia.py:186`, `app/ponto/services/cartorio.py:1674`.
6. **O selo de relógio continua aceitando congelamento por arquivo.** Reintroduzir `timezone.localdate()` numa classe descongelada do mesmo arquivo ainda passa pelo atalho que encontra `freeze_time`. As três classes da c3 estão congeladas e usam datas explícitas. Os cenários mantêm os deslocamentos anteriores de três e cinco dias e a janela relativa do diagnóstico. Cobertura anterior específica de virada de relógio [nao verificado]. `app/core/tests/test_selo_teste_sem_relogio.py:28`, `app/api/tests/test_dia_do_colab.py:39`, `app/api/tests/test_dia_do_colab.py:56`, `app/api/tests/test_dia_do_colab.py:253`, `app/api/tests/test_dia_do_colab.py:279`, `app/api/tests/test_diagnostico_escala.py:28`, `app/api/tests/test_diagnostico_escala.py:80`, anexo `x_1_diff.patch`.

## Escrita, saídas e consumidores

| Campo da ata | Escritor e leitores |
|---|---|
| `acesa` | `lampadas_do_dia` escreve `True`, `False` ou `None`. A dispensa pode acender e o teto pode substituir `False` por `None` com `pendente=True`. A consulta compartilhada lê pelo estado lavrado. `app/ponto/services/cartorio.py:705`, `app/ponto/services/cartorio.py:744`, `app/ponto/services/cartorio.py:879`, `app/ponto/services/cartorio.py:979`, `app/ponto/services/lastro.py:403`. |
| `luz` | O cartório grava a hora da coluna ou a hora encontrada por proximidade. A grade fornece a hora planejada na isenção. A dispensa integral ou por justificativa limpa a luz. `como_acendeu` só lê `luz` depois dos carimbos. `app/ponto/services/cartorio.py:705`, `app/ponto/services/cartorio.py:744`, `app/escala/utils.py:914`, `app/ponto/services/cartorio.py:879`, `app/ponto/services/lastro.py:394`. |
| `isencao`, `dispensada` | A grade origina o crédito e a dispensa parcial. O cartório propaga ambos e escreve a dispensa integral ou por justificativa. A leitura dá precedência à dispensa se os dois carimbos estiverem presentes. A porta `lavrar_veredito` recebe e grava a ata. `app/escala/utils.py:914`, `app/escala/utils.py:1373`, `app/ponto/services/cartorio.py:621`, `app/ponto/services/cartorio.py:876`, `app/ponto/services/lastro.py:394`, `app/ponto/services/cartorio.py:2183`, `app/ponto/portas/celula.py:1282`. |

- **Saída por marco.** Luz real, inclusive `00:00`, dá `(true, batida, HH:MM)`. Dispensa e isenção carimbadas em lâmpada acesa dão `(false, dispensa|isencao, null)`. O motivo específico da dispensa fica fora do JSON. Apagada, indeterminada ou legada com luz sem `acesa` dá `(false, null, null)`. A base ainda publicava `marcou_as` na forma legada só com luz. Ata agregada ou vazia deixa o diagnóstico sem lâmpadas e o dia publica os marcos recuperáveis do DNA com `sem_lampada=true` e os três campos nulos. Após relavra por troca de marco, sai a nova hora prevista em `marco` e a hora real em `marcou_as` quando a batida acende o novo marco. `app/ponto/services/lastro.py:394`, `app/ponto/services/dia_do_colab.py:30`, `app/ponto/services/diagnostico_escala.py:155`, `app/ponto/portas/celula.py:527`, `app/ponto/services/cartorio.py:744`, anexo `x_1_diff.patch`.
- **Frase e bordas.** Sem célula, diz que nenhuma marca foi cobrada. Sem trabalho, diz que nenhuma era esperada e pode acrescentar dispensas e isenções. Na discordância, preserva o aviso, conta `len(marcos)` como cobradas e `len(batidas)` como batidas civis, depois acrescenta as duas categorias. Esses ramos retornam antes das sobras. O dia aceita data futura explícita, embora o cartório vede lavra futura. No dia em curso, o leitor usa a mesma frase e pode ler uma ata parcial ou ainda ausente. A API de diagnóstico limita a janela a hoje e exclui o último dia do indicador de trabalho sem turno. `app/ponto/services/dia_do_colab.py:121`, `app/api/views_mensageria.py:1752`, `app/api/views_mensageria.py:1976`, `app/api/views_mensageria.py:2022`, `app/ponto/services/cartorio.py:1591`, `app/ponto/services/cartorio.py:2415`, `app/ponto/services/diagnostico_escala.py:237`.
- **Quem recebe.** As duas APIs entregam os blocos, a ficha do copiloto inclui o dia em `hoje`, e `mensageria/nucleo` busca e injeta os blocos completos. O prompt manda usar a frase pronta, os marcos e, no diagnóstico, `tipo_trocado` e `acoes`. A c3 remove **Corrigir tipo** disparado por isenção ou dispensa. Também pode remover o dia da lista de discordâncias quando essa era a única causa e o dia não foi pedido. A tela de calendário lê a grade, a pauta lê as apagadas explícitas e os links de ação levam às telas existentes. Consumo direto dos cinco campos em template ou JavaScript e a resposta efetiva do copiloto [nao verificado]. `app/api/views_mensageria.py:1993`, `app/api/views_mensageria.py:2025`, `app/colaboradores/services/ficha.py:282`, `mensageria/nucleo/core_client.py:352`, `mensageria/nucleo/ferramentas.py:1062`, `mensageria/nucleo/copiloto.py:223`, `mensageria/nucleo/copiloto.py:239`, `app/ponto/services/diagnostico_escala.py:108`, `app/ponto/services/diagnostico_escala.py:220`, `app/ponto/services/diagnostico_escala.py:230`, `app/colaboradores/services/calendario.py:463`, `app/pautas/services.py:462`.

## C2 e provas

A cura da **leitura duplicada** está na origem. Os dois serviços delegam os três campos à mesma função. A **classe no relógio real** também foi curada na origem. Quanto à **falsa órfã da véspera**, a consulta deixou de deduzir casamento da lista civil. O teste confirma o dia do turno pela autoridade e preserva a saída civil no JSON. Os bloqueios acima ficam na transposição das sobras lavradas para a frase. O diff de produção é de leitura e apresentação, sem novo escritor ou alteração de cálculo, rubrica, TXT ou folha. `app/ponto/services/lastro.py:401`, `app/ponto/services/dia_do_colab.py:40`, `app/ponto/services/diagnostico_escala.py:162`, `app/api/tests/test_dia_do_colab.py:223`, `app/api/tests/test_dia_do_colab.py:253`, `app/docs/LEIS.md:97`, anexo `x_1_diff.patch`.

| Teste novo | O que morde | [nao verificado]
|---|---|
| Dispensa e isenção no dia | Na main, o primeiro erro de cada teste é `bateu=true`. Também cobram hora nula, categoria e frase. `app/api/tests/test_dia_do_colab.py:150`, `app/api/tests/test_dia_do_colab.py:178`. |
| Meia-noite no dia e no diagnóstico | A main já preservava `00:00` e a ação legítima. O primeiro RED é a ausência de `acendeu_por`. Os asserts de hora e ação protegem o comportamento anterior. `app/api/tests/test_dia_do_colab.py:199`, `app/api/tests/test_diagnostico_escala.py:181`, anexo `x_1_diff.patch`. |
| Isenção e dispensa no diagnóstico | A main encontra a saída real às `17:00` pela luz sintética da isenção e oferece **Corrigir tipo**. O teste exige que a saída continue na lista. `app/api/tests/test_diagnostico_escala.py:150`, `app/api/tests/test_diagnostico_escala.py:156`. |
| Véspera e órfã com outro marco batido | O mutante `m01` morde os dois lados da cura e `m02` morde o silêncio indevido. Contra a main, o teste da véspera chega primeiro à asserção de duas isenções, antes da frase indevida. O RED específico da véspera é contra a regra da c2. `app/api/tests/test_dia_do_colab.py:234`, `app/api/tests/test_dia_do_colab.py:248`, anexo `x_9_red.txt:2`. |
| Delegação dos dois leitores | Compara os valores e cobra uma chamada por lâmpada em cada serviço. `m03` e `m04` mordem a cópia local mesmo quando ela devolve os mesmos valores. `app/api/tests/test_diagnostico_escala.py:194`, `app/api/tests/test_diagnostico_escala.py:215`, anexo `x_9_red.txt:8`. |

Faltaram mutantes para **tratar toda sobra como falha de casamento**, **ignorar a forma legada `n_orfas`** e **reintroduzir relógio real só na segunda classe**. A prova da véspera planta as atas e a prova da órfã usa o mesmo dia civil. Nenhuma delas cobre uma sobra produzida pelo cartório e guardada em outra linha. `app/api/tests/test_dia_do_colab.py:217`, `app/api/tests/test_dia_do_colab.py:244`, `app/escala/utils.py:1898`, `app/core/tests/test_selo_teste_sem_relogio.py:34`, anexo `x_7_entrega_c3.md`, seção de mutantes.

O anexo registra `rc=0` em 1.536 testes e `rc=1` nos 15 mutantes. Conferi a árvore em leitura. Execução independente da suíte, identidade Git do hash, incidência em produção e efeito financeiro em produção [nao verificado]. Anexo `x_9_red.txt:1`. [nao verificado]

## 17/12 15:07 · sessao db75611b30fa · NOTURNO-FOLGA-E-ENTRADA-1712-1505 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a trava do item (5) e confirmar o alcance da entrada no chat | onde: app/docs/CORTES.md:688

**1. Divergência do aval.** O item (5) diz que a `MOTOR-LE-O-TURNO` segue travada pela PAR. O corte das 14:30 encerrou a PAR sem pouso, e o BACKLOG registra expressamente que ela deixou de travar a `MOTOR-LE-O-TURNO` às 14:35. Refazer o escopo sobre a main sem a PAR é coerente com esse estado. O D+1 continua com a `MOTOR-LE-O-TURNO`, e o `!` da linha 2691 já foi respondido com o sítio atribuído à `VAO-DA-JORNADA-JUIZ`. `x_aval.txt:1`, `app/docs/CORTES.md:688–689`, `app/docs/BACKLOG.md:2538`, `app/docs/PROMPTS.md:3609`.

Fora essa divergência e a emenda deliberada, o `!` delimitado, o RED, a mão única e o opus final são compatíveis com o rito. A linha antiga do RELATO já consta como `RESPONDIDA`. O TXT pelo fluxo vigente e a lista ao DP são compatíveis com manter o exportado intacto, desde que o fluxo preserve o portão de HE aplicável. O estado da comp 11 e a existência do `PROXIMO.md` fora da cópia ficam [nao verificado]. `CLAUDE.md:119`, `CLAUDE.md:159–164`, `CLAUDE.md:189–192`, `.claude/skills/cura-e-selos/SKILL.md:15–19`, `.claude/skills/codex-e-agentes/SKILL.md:28`, `app/docs/RELATO.md:10020`, `app/docs/LEIS.md:160–161`, `app/docs/CORTES.md:690`.

**2. Sítios e efeito no motor.**

- **Folga.** `motor_calculo_v2.py:1594` é o sítio certo. O mensal chama a guarda depois de calcular o par. Quando a guarda incide, ela publica os minutos para a Gestão de HE, zera trabalhado, noturno e outras rubricas, e colapsa o par efetivo. A lavratura já lê o adicional noturno da folga. Preservar esse adicional no ramo bloqueado tem efeito próprio, enquanto liberar o par inteiro também mudaria a rubrica da folga. `app/ponto/motor_calculo_v2.py:1620–1654`, `app/ponto/motor_calculo_v2.py:1655–1675`, `app/ponto/motor_calculo_v2.py:2741–2745`, `app/ponto/services/dia_pago.py:238–255`.
- **Entrada.** `janela_he.py:107` devolve o marco efetivo, os minutos de fora e o sinal de teto. O chamador direto é `MotorBase._entrada_efetiva`, que trata a autorização e acusa Cadastro x Realidade. Ele é chamado por `_janela_do_par` e também diretamente pelo `Motor12x36ComEscala`, para pontualidade. O import em `calculador/regras.py:30` existe para o selo. `app/ponto/janela_he.py:107–136`, `app/ponto/motor_calculo_v2.py:1875–1898`, `app/ponto/motor_calculo_v2.py:1965–1973`, `app/ponto/motor_calculo_v2.py:3845–3856`, `app/ponto/calculador/regras.py:30`.
- **Linhas com o mesmo efeito.** Hoje o 12x36 e o Comercial usam o mesmo `e` para o trabalhado integral e para a base da HE. Trocar só o retorno do recorte alargaria os dois. O ajuste precisa alcançar `_entrada_efetiva` e `_janela_do_par`, as contas e os recortes de pausa desses dois motores, e a gravação da base, que hoje só representa uma saída recortada. Se o alcance incluir o Partido, também entram a duração do par e a soma que alimenta a HE diária e semanal, inclusive o ganho noturno usado na base diária. O crédito de pares fechados no dia aberto e o leitor de segmentos do calculador também consomem a base existente e precisam ser conferidos se o contrato ganhar um marco de entrada. `app/ponto/motor_calculo_v2.py:1885–1898`, `app/ponto/motor_calculo_v2.py:1965–1992`, `app/ponto/motor_calculo_v2.py:3053–3063`, `app/ponto/motor_calculo_v2.py:3093–3101`, `app/ponto/motor_calculo_v2.py:3509–3527`, `app/ponto/motor_calculo_v2.py:3550–3555`, `app/ponto/motor_calculo_v2.py:3198–3208`, `app/ponto/motor_calculo_v2.py:3250–3252`, `app/ponto/motor_calculo_v2.py:3410–3429`, `app/ponto/motor_calculo_v2.py:3454–3464`, `app/ponto/motor_calculo_v2.py:2838–2854`, `app/ponto/calculador/alimentacao.py:167–175`.

**3. Virada ou todo par.** A lei escrita anterior **não resolve essa escolha para a entrada**. A L-097 e a resposta de 23/11 dizem que o trecho preservado é o **após a saída**. A V6 diz que antecipação e prorrogação pertencem à mesma jornada e remete a classificação à apuração. O `!` posterior limitou o pouso da cauda aos turnos que cruzam, no 12x36 e no Comercial. O novo literal manda contar o trecho antes do marco, sem escrever a condição de virada, e remete ao precedente da saída. Falta fixar se essa remissão também importa o limite do pouso. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:2846`, `app/docs/PROMPTS.md:2852`, `app/docs/PROMPTS.md:3052`, `app/docs/PROMPTS.md:3087`, `x_aval.txt:1`.

**4. Pontualidade.** Sim, uma troca ingênua pode reduzir indevidamente atraso ou saída antecipada. A L-097 preserva a vedação de compensação, e o corte de 01/10 já manda usar o trabalhado real no teto da L-093. Hoje o teto soma `minutos_trabalhados + minutos_fora_janela`. Na saída preservada, o motor devolve a batida para o trabalhado, **zero** para essa soma de fora e o marco para a base da HE. O julgamento das pontas usa as batidas cruas. Na entrada, manter o mesmo minuto nos dois termos reduziria artificialmente o teto. `app/docs/LEIS.md:113`, `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:14`, `app/ponto/motor_calculo_v2.py:1334–1344`, `app/ponto/motor_calculo_v2.py:1944–1948`, `app/ponto/motor_calculo_v2.py:2470`.

**5. Noturno em folga com HE recusada.** Para **folga comum efetivamente trabalhada**, os cortes são compatíveis. O de 30/09 manda pagar o adicional. O de 26/10 manda levar o dia inteiro sem previsto à Gestão de HE. Os cortes de 27–29/11 mantêm a pendência da folga comum e tratam da exceção e da recusa no fluxo de **feriado**. A pendência continua sujeita ao portão do TXT, cujo corte de 17/12 prevê reter só o colaborador acima do limite e sem decisão. A confirmação do trabalho em cada folga raspada e o valor devido por colaborador ficam [nao verificado]. `app/docs/PROMPTS.md:299`, `app/docs/PROMPTS.md:1494`, `app/docs/PROMPTS.md:3176`, `app/docs/PROMPTS.md:3251`, `app/docs/LEIS.md:117`, `app/docs/CORTES.md:690`.

## 17/12 15:06 · sessao 65c2c601c8b5 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 8 | proximo: selar a transição da trilha antiga antes do pouso | onde: bin/acorda.py:484

## BLOQUEIO

1. **Reserva f2 sem inode pode prender a obra inteira.** Uma última tentativa com `RESERVADO` de três campos, `LANCADO` com executor e leitor, e sem `FIM` entra em `_reservas_abertas`. Mesmo depois de os dois processos saírem e a lease soltar, o cron exige quatro campos e a baixa agora recusa a reserva. O juiz barra até um gatilho independente da mesma obra. A f3 ainda permitia à sessão dar baixa nesse estado. Se o leitor original já saiu sem gravar `FIM`, falta uma porta de recuperação na cópia. Quantas reservas desse formato existem no pouso [nao verificado]. `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:390`, `bin/rc_sem_colher.py:493`, `bin/rc_sem_colher.py:744`, `bin/acorda.py:377`, `bin/acorda.py:427`, `bin/acorda.py:484`, `x_1_diff_f4.patch:6`

2. **O veto legado alcança um recibo comprovadamente novo.** O parser aceita `RESERVADO` com a identidade de A seguido de `LANCADO` com PID único. Publique B, de identidade diferente, no mesmo caminho, e aponte o plano para outro lançador elegível. A f4 ainda veta B pelo caminho do gatilho. A regra julgada pede a recusa quando a trilha deixa A e B indistinguíveis. O selo troca o recibo no mesmo caminho e confere só a listagem. Para conferir elegibilidade, troca também o caminho do gatilho. `x_5_julgamento.md:9`, `bin/tests/test_colher_rc.sh:172`, `bin/tests/test_colher_rc.sh:1360`, `bin/tests/test_colher_rc.sh:1369`, `bin/rc_sem_colher.py:489`, `bin/rc_sem_colher.py:550`, `bin/rc_sem_colher.py:740`

3. **A colheita passou a poder rearmar um recibo legado já disparado.** Sequência aceita pelo código: `LANCADO` PID único sem reserva vinculante, `FIM` correspondente, o mesmo verde ainda no caminho, V6 já gravada e `PROXIMO` ainda apontando ao lançador original. A sessão reapresenta a marca com outro lançador elegível. Na f3, o consumo pela hora classificava o plano anterior como armado e a colheita o preservava. Na f4, o `FIM` tira o gatilho do veto legado, o consumo perde o vínculo e a colheita pode instalar o novo plano. A próxima passagem pode dar o segundo GO. A presença dessa sequência na trilha viva [nao verificado]. `x_1_diff_f4.patch:46`, `bin/rc_sem_colher.py:418`, `bin/rc_sem_colher.py:489`, `bin/rc_sem_colher.py:640`, `bin/rc_sem_colher.py:793`, `bin/rc_sem_colher.py:990`, `bin/colher_rc.py:130`, `bin/colher_rc.py:169`, `bin/acorda.py:604`

## Julgamento e saída da sessão

- **x_5, item 1.** O mesmo gatilho com `LANCADO` legado sem `FIM` barra o GO pelo lançador alternativo e devolve a pendência. A cura na origem tem as duas bordas acima. Para PID único sem reserva, a sessão pode colher o resultado comprovado e publicar o passo seguinte com um gatilho genuinamente novo, ou registrar um plano terminal quando couber. Isso encaminha a obra. A entrada antiga continua na trilha e a baixa exige uma tentativa aberta. O julgamento relata 16 pares, sem as linhas necessárias para atribuir uma saída a cada um [nao verificado]. `x_5_julgamento.md:7`, `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:740`, `bin/rc_sem_colher.py:982`, `bin/rc_sem_colher.py:1095`, `bin/colher_rc.py:144`, `bin/acorda.py:480`
- **x_5, itens 2 e 3.** A baixa sem identidade foi curada na origem, sob `lanca.lock`, antes de abrir a etapa. Com identidade correta, executor ou leitor registrado vivo ou incerto barra a baixa. A lease original viva também barra, inclusive se a pasta foi movida. O leitor pode gravar `FIM`, o cron pode reconciliar com a prova exigida e a sessão pode usar `--baixa-manual` quando a lease soltar. O vínculo com o descritor do titular ficou fora da f4 por decisão do brief. `x_2_brief.md:27`, `bin/acorda.py:373`, `bin/acorda.py:419`, `bin/acorda.py:476`, `bin/acorda.py:484`, `bin/acorda.py:489`, `bin/acorda.py:499`, `bin/acorda.py:626`
- **Consumo armado.** Um verde legado efetivamente usado, sem vínculo demonstrável, pode reaparecer em consultas sucessivas. `RC SEM COLHER` tem corte de 24 h e respeita a marca V6. Só marcar `colhido` pode deixar `RC SEM PROXIMA` se o plano armado continuar sem prova de consumo. A sessão resolve a pendência pela colheita com um próximo válido. `bin/rc_sem_colher.py:156`, `bin/rc_sem_colher.py:258`, `bin/rc_sem_colher.py:793`, `bin/rc_sem_colher.py:931`, `bin/rc_sem_colher.py:1020`, `bin/colher_rc.py:121`

## FILA

- **A→B→A e morte falsa.** A ACORDA pode fotografar A, o titular confirmar e herdar B, e A voltar antes do segundo `lstat`. A reserva identifica A. Se executor e leitor saírem e um descendente mantiver B, a reconciliação ou a baixa pode fechar pela identidade errada. A f4 preserva essa fronteira. A porta que produz A→B→A na pasta da etapa em produção [nao verificado]. `bin/acorda.py:275`, `bin/acorda.py:436`, `bin/acorda.py:502`, `bin/acorda.py:567`, `bin/acorda.py:587`, `bin/codex_admissao.py:295`
- **Lease da substituta.** Com identidade válida na reserva, a baixa ainda pode tomar temporariamente a trava da pasta atual antes de comparar os inodes. Ela solta a trava ao sair. Esse caminho já existia na f3. `bin/acorda.py:493`, `bin/acorda.py:499`, `bin/acorda.py:502`, `bin/acorda.py:509`
- **Trilha nova, segundo GO após `FIM`.** Depois do fim, a reserva deixa o índice da obra. Uma republicação direta do mesmo recibo para outro lançador elegível consulta outro par e pode partir de novo. A deduplicação da f3 já tinha essa fronteira. `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:493`, `bin/rc_sem_colher.py:640`, `app/docs/RELATO.md:500`
- **Cinco itens herdados.** Tradução do `75` remoto da suíte, origem do marcador `LIMITE`, cauda incompleta, espera que só reconsulta diante de `.rc` e limitador de `RECUSA` por par. `bin/suite.sh:391`, `bin/codex_pergunta.sh:1142`, `bin/acorda.py:382`, `bin/disjuntor.py:4019`, `bin/rc_sem_colher.py:809`

**Mutante provável.** Retirar só a checagem do PID do leitor na baixa. O selo põe o executor vivo e o leitor em `0 ?`. O caso que deve matar o mutante tem executor morto, lease solta e leitor vivo aguardando `lanca.lock` para gravar `FIM`. Sobrevivência por execução [nao verificado]. `bin/acorda.py:367`, `bin/acorda.py:373`, `bin/acorda.py:489`, `bin/tests/test_colher_rc.sh:1282`

**Prova disponível.** Os cinco blobs conferem com os destinos dos diffs. O vínculo com o commit pedido [nao verificado]. `x_1_diff_f4.patch:2`, `x_7_diff_fatia.patch:2`. `x_9` registra três selos com rc 0. Nos três mutantes, a saída exibida é a falha injetada de publicação do caso `sem_marca_orfa`. A mordida na assertiva esperada de cada mutante [nao verificado]. `x_9_red.txt:1`, `x_9_red.txt:4`, `bin/tests/test_colher_rc.sh:841`, `bin/tests/test_colher_rc.sh:855`. A verificação foi estática e uma janela de leitura passou do limite, com 150 linhas [nao verificado].

## 17/12 15:05 · sessao 14ecac26c07e · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code roda a matriz e o RED integral | onde: bin/codex_runner_compara.py:616

O diff está na cópia em `64a783b51aa1a66dc11e0bbf3d41e8aa92e33ea6`. O runner monta o prompt a partir da pergunta e dos anexos resolvidos, chama o raspador existente e corta o dado raspado em 300.000 bytes. O rodapé começa logo depois do último byte, sem aviso adicional, como no wrapper. (`bin/codex_runner.py:234`, `bin/codex_runner.py:263`, `bin/codex_runner.py:313`, `bin/codex_pergunta.sh:884`, `bin/codex_pergunta.sh:911`)

O comparador ajusta o caminho da cópia no cabeçalho do oráculo e confronta os bytes do stdin. Em divergência, mostra tamanho, SHA-256 e a primeira posição diferente, com índice a partir de zero. O placar imprime o HEAD, os três SHA-256, a fixture e o par `abriu`/`fechou` filtrado por obra e PID. Conferi o placar com uma trilha sintética e confirmei que uma abertura sem fecho diverge. A trilha da matriz integral fica [nao verificado]. (`bin/codex_runner_compara.py:491`, `bin/codex_runner_compara.py:511`, `bin/codex_runner_compara.py:657`)

### Controles antes e depois

Antes, o laudo registrava 47 casos, 16 controles e sete `NAO COBERTO`. A seleção agora tem 54 casos, com sete sondas novas e zero promoções de `NAO COBERTO`. Compilei os 47 mutantes de caso. O resultado integral dos 47 casos anteriores fica [nao verificado]. (`x_4_matriz_e_red.txt:2`, `x_4_matriz_e_red.txt:19`, `bin/codex_runner_compara.py:104`, `bin/codex_runner_compara.py:131`, `bin/codex_runner_compara.py:958`)

Nas sondas locais, executei o trecho real de montagem do wrapper e o runner com replay falso. A resolução da origem foi simulada na fixture sem metadados Git. Os cinco casos de stdin deram bytes iguais com a cura e divergiram com seus mutantes. As duas recusas deram rc 4 e zero chamadas registradas, enquanto os mutantes deram rc 97 e uma chamada. (`bin/codex_pergunta.sh:873`, `bin/codex_runner_compara.py:328`, `bin/codex_runner_compara.py:758`, `bin/codex_runner_compara.py:1161`)

| Controle | Efeito observado com o mutante |
|---|---|
| Ordem dos anexos | Primeiro byte diferente `a` → `b`, com o mesmo tamanho. `bin/codex_runner_compara.py:758` |
| Raspagem | O bruto chega ao stdin, `[` → `N`, com 23 bytes a mais. `bin/codex_runner_compara.py:760` |
| 299.999 bytes | Limite de 299.998 perde um byte do dado. `bin/codex_runner_compara.py:763` |
| 300.000 bytes | Limite de 299.999 perde um byte do dado. `bin/codex_runner_compara.py:765` |
| 300.001 bytes | Limite de 300.001 inclui `0xa9`, o segundo byte do caractere cortado. `bin/codex_runner_compara.py:767` |
| Falha do envelope | Ignora o rc do falso e registra uma chamada. `bin/codex_runner_compara.py:769` |
| Falha da raspagem | Encaminha o bruto após a recusa e registra uma chamada. `bin/codex_runner_compara.py:771` |

### Comandos para o Code

A partir da raiz da cópia, o primeiro comando executa a matriz e o segundo acrescenta os controles e mutantes do RED. (`bin/codex_runner_compara.py:632`, `bin/codex_runner_compara.py:685`)

```bash
FIXTURE=$(mktemp -d "$PWD/app/esmeril-guarda3.XXXXXX")
export PYTHONDONTWRITEBYTECODE=1
args=(--pasta "$FIXTURE" --wrapper bin/codex_pergunta.sh --runner bin/codex_runner.py)
python3 -B bin/codex_runner_compara.py "${args[@]}"
python3 -B bin/codex_runner_compara.py "${args[@]}" --red
```

### Mutantes

Cada bloco se aplica separadamente à cura. Os sete passaram em `git apply --check`. (`bin/codex_runner_compara.py:758`, `bin/codex_runner_compara.py:841`)

**Ordem dos anexos** (`bin/codex_runner.py:294`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -293,3 +293,3 @@
                     raise Recusa(4, mensagem)
-            for nome_anexo, anexo in anexos:
+            for nome_anexo, anexo in reversed(anexos):
                 arquivo.write(os.fsencode(f"== anexo: {nome_anexo} ==\n"))
```

**Pular a raspagem** (`bin/codex_runner.py:297`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -296,2 +296,3 @@
                 arquivo.write(destinos.conferir(anexo, pasta).read_bytes())
+        return bruto.read_bytes()[:CORTE_PROMPT]
         raspador = destinos.conferir(fonte.with_name("raspar_publico.py"), pasta)
```

**Corte com 299.999 bytes** (`bin/codex_runner.py:308`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -307,3 +307,3 @@
             with (pub / "SESSAO.md").open("rb") as raspado:
-                return raspado.read(CORTE_PROMPT)
+                return raspado.read(CORTE_PROMPT - 2)
         except (OSError, subprocess.TimeoutExpired) as erro:
```

**Corte com 300.000 bytes** (`bin/codex_runner.py:308`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -307,3 +307,3 @@
             with (pub / "SESSAO.md").open("rb") as raspado:
-                return raspado.read(CORTE_PROMPT)
+                return raspado.read(CORTE_PROMPT - 1)
         except (OSError, subprocess.TimeoutExpired) as erro:
```

**Corte com 300.001 bytes** (`bin/codex_runner.py:308`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -307,3 +307,3 @@
             with (pub / "SESSAO.md").open("rb") as raspado:
-                return raspado.read(CORTE_PROMPT)
+                return raspado.read(CORTE_PROMPT + 1)
         except (OSError, subprocess.TimeoutExpired) as erro:
```

**Falha do envelope** (`bin/codex_runner.py:292`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -291,3 +291,3 @@
                     raise Recusa(4, mensagem) from erro
-                if resultado.returncode:
+                if False:
                     raise Recusa(4, mensagem)
```

**Falha da raspagem** (`bin/codex_runner.py:305`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -305,3 +305,3 @@
             if resultado.returncode:
-                raise Recusa(4, "codex: raspagem recusou (rc 4)")
+                return bruto.read_bytes()[:CORTE_PROMPT]
             with (pub / "SESSAO.md").open("rb") as raspado:
```

## 17/12 14:58 · sessao cd818c44b3b5 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: obter aval para preparar os pares por dia antes do cálculo | onde: app/ponto/motor_calculo_v2.py:2742

O laço mensal atribui o dia e já calcula cada par. Para cumprir a decisão de apurar o déficit uma vez por jornada e publicá-lo após o último vão reconhecido, preciso reunir os pares pelo dia já atribuído antes dessa chamada. O trecho `2697–2776` está fora do censo autorizado. A cura ficou pendente nesse ponto. [app/ponto/motor_calculo_v2.py:2697] [app/ponto/motor_calculo_v2.py:2742] [app/docs/LEIS.md:154]

Escrevi 14 métodos de teste, incluindo o caso 15, o controle `60/20 → 40` e a conferência de motor e oráculo no `DiaPago`. A sintaxe passou pela análise do Python. A suíte e os REDs por valor estão [nao verificado]. [app/ponto/tests/test_intervalo_pre_assinalado.py:47] [app/ponto/tests/test_intervalo_pre_assinalado.py:77] [app/ponto/tests/test_intervalo_pre_assinalado.py:127] [app/ponto/tests/test_intervalo_pre_assinalado.py:215] [nao verificado]

A entrega desta volta contém somente o arquivo novo de testes. O motor e as expectativas vizinhas ficaram intactos. Os diffs aplicáveis dos mutantes dependem da cura pendente. [app/ponto/tests/test_intervalo_pre_assinalado.py:1] [app/ponto/motor_calculo_v2.py:2742] [nao verificado]

LEI-AKITA padrao=Single Writer Principle. [app/docs/LEIS.md:154]

## 17/12 14:56 · sessao 0ed960c58b16 · RECALCULO-APAGA-APROVACAO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar C2–C4 na base e verificar a suíte e os mutantes antes do opus | onde: app/ponto/tests/test_recalculo_apaga_aprovacao.py:201

O diff está na cópia, em [fechamento.py](/home/ronald/wt-codex-recalculo-apaga-aprovacao-144729/app/ponto/services/fechamento.py:1363) e [test_recalculo_apaga_aprovacao.py](/home/ronald/wt-codex-recalculo-apaga-aprovacao-144729/app/ponto/tests/test_recalculo_apaga_aprovacao.py:28).

- **Recálculo sem TXT vigente.** O mensal lido aberto usa a lista já existente de colunas calculadas. A criação continua pelo `get_or_create`, e a escrita mensal e a do `DiaPago` continuam na mesma transação. O recorte entregue conserva o escritor anterior, a guarda e o caminho de Pauta. `app/ponto/services/fechamento.py:1077` · `app/ponto/services/fechamento.py:1159` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1426` · `app/ponto/services/fechamento.py:1522`
- **Aprovação individual sem TXT vigente.** O `UPDATE` condicional por PK grava `status`, `aprovado_por`, `aprovado_em` e `atualizado_em`. A releitura devolve a linha gravada ou levanta `DoesNotExist` se ela sumiu. A segunda aprovação mantém o `ValueError` e a mensagem do modelo. O ramo entregue segue pelo `save()` anterior. `app/ponto/services/fechamento.py:1608` · `app/ponto/services/fechamento.py:1615` · `app/ponto/models.py:497`
- **Efeitos do `save()`.** Os dois escritores registram explicitamente `atualizado_em`, que vinha do `auto_now`. O recálculo continua registrando `derivado_em`. A inspeção do `save()` do modelo encontrou a recusa de segunda aprovação e a chamada a `super().save()`. A busca na cópia não encontrou receptor de `pre_save` ou `post_save` para o mensal. Receptores instalados em execução [nao verificado]. `app/ponto/models.py:484` · `app/ponto/models.py:497` · `app/ponto/apps.py:7` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1415` · `app/ponto/services/fechamento.py:1617`

Os oito casos foram escritos com o serviço ainda na base. As corridas usam POSTs em threads distintas, conferem os PIDs dos backends PostgreSQL e liberam o ato atrasado depois do retorno e da leitura pós-commit do primeiro. Os REDs esperados são a comparação final do carimbo em C2, do carimbo e da observação em C3 e das cifras e da derivação em C4. Sintaxe, diff e aplicabilidade dos mutantes abaixo passaram nas verificações estáticas. Execução em PostgreSQL, ponto efetivo de falha, morte dos mutantes e suíte [nao verificado]. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:118` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:212` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:230` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:248`

**Mutantes independentes**

**(a)** Volta ao `save()` integral quando o recálculo leu aberto. C2 e C3 devem falhar na comparação final. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:212` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:230`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1360,7 +1360,7 @@
                     # `motivos_espelho`/`causa_espelho`/`previsto_em`. Nao ha segunda derivacao aqui: e a
                     # escolha entre entregar o objeto ou uma fatia dele.
                     leitura[colab.pk] = _forma_da_leitura(fechamento, retornar_objeto)
-                elif fechamento.status == 'aberto' and colab.empresa_id in _exportadas:
+                elif fechamento.status == 'aberto':
                     # O48 passo 6: o carimbo da lavra vai AQUI, no ramo que ESCREVE, e nao junto da
                     # derivacao do previsto (linha ~671), que mora dentro de um `try`: carimbar la daria
                     # registro gravado SEM carimbo quando a grade falha, que e exatamente a ambiguidade
```

**(b)** Restaura o `save()` integral da aprovação. C4 deve flagrar a reposição das cifras e da derivação antigas. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:248`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1602,26 +1602,7 @@
 def aprovar(fechamento, *, por):
-    """Carimba um mensal e devolve a linha gravada."""
-    from django.db import transaction
-    from folha.export import competencia_entregue
-    from ponto.models import FechamentoMensal
-
-    if competencia_entregue(fechamento.colaborador.empresa_id, fechamento.mes, fechamento.ano):
-        fechamento.status = 'aprovado'
-        fechamento.aprovado_por = por
-        fechamento.aprovado_em = timezone.now()
-        fechamento.save()
-        return fechamento
-
-    linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
-    with transaction.atomic():
-        alterados = linha.exclude(status='aprovado').update(
-            status='aprovado', aprovado_por=por,
-            aprovado_em=timezone.now(), atualizado_em=timezone.now(),
-        )
-        gravado = linha.get()
-        if not alterados:
-            raise ValueError(
-                'Fechamento aprovado nao pode ser alterado. '
-                'Reabra explicitamente antes de editar.'
-            )
-    return gravado
+    """Um colaborador (aprovar_colaborador): save inteiro, como sempre foi."""
+    fechamento.status = 'aprovado'
+    fechamento.aprovado_por = por
+    fechamento.aprovado_em = timezone.now()
+    fechamento.save()
+    return fechamento
```

**(c)** Retira a condição de estado. C5 deve falhar porque o segundo POST deixa de levantar `ValueError`. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:255`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1614,7 +1614,7 @@
 
     linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
     with transaction.atomic():
-        alterados = linha.exclude(status='aprovado').update(
+        alterados = linha.update(
             status='aprovado', aprovado_por=por,
             aprovado_em=timezone.now(), atualizado_em=timezone.now(),
         )
```

**(d)** Omite `horas_trabalhadas` do recálculo. C1–C4 e C6 devem falhar na conferência da lavra. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:109`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1385,7 +1385,6 @@
                     # secao 4 do CLAUDE.md ja descreve ("a forense le a versao nova achando que le a original").
                     FechamentoMensal.objects.filter(pk=fechamento.pk).update(
                         atualizado_em=timezone.now(),
-                        horas_trabalhadas=fechamento.horas_trabalhadas,
                         horas_noturnas=fechamento.horas_noturnas,
                         horas_extras=fechamento.horas_extras,
                         horas_extras_50=fechamento.horas_extras_50,
```

**(e1)** Omite o autor. **(e2)** omite o instante. Cada variante deve derrubar C2, C4, C5 e C6 na comparação do carimbo. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:210` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:246` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:265` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:282`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1615,7 +1615,7 @@
     linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
     with transaction.atomic():
         alterados = linha.exclude(status='aprovado').update(
-            status='aprovado', aprovado_por=por,
+            status='aprovado',
             aprovado_em=timezone.now(), atualizado_em=timezone.now(),
         )
         gravado = linha.get()
```

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1616,7 +1616,7 @@
     with transaction.atomic():
         alterados = linha.exclude(status='aprovado').update(
             status='aprovado', aprovado_por=por,
-            aprovado_em=timezone.now(), atualizado_em=timezone.now(),
+            atualizado_em=timezone.now(),
         )
         gravado = linha.get()
         if not alterados:
```

Para os controles, retirar a gravação na reabertura deve derrubar C6 na limpeza do carimbo. Dispensar `turno_aberto` na view deve derrubar C7 na resposta do POST. Retirar `(9, 2026)` da guarda deve derrubar C8 na contagem de processados. Execução desses mutantes [nao verificado]. `app/ponto/services/fechamento.py:1635` · `app/ponto/views.py:1533` · `app/ponto/services/fechamento.py:39` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:280` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:293` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:308`

LEI-AKITA padrao=Single Writer Principle `app/docs/GLOSSARIO.md:12` · `app/core/portas.py:505`

## 17/12 14:54 · sessao 008343ffc98b · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code e opus verificarem a candidata pelo RED-CERTO | onde: bin/tests/test_colher_rc.sh:470

A tentativa adicional de rodar `reserva_pelo_par` criou `logs/acorda`, um caminho ignorado pelo Git, dentro da fixture temporária. A fixture foi removida ao fim do ensaio. Pela regra do brief, isso aciona o descarte da volta. O diff está nos três arquivos pedidos. `bin/tests/test_colher_rc.sh:134`, `bin/tests/test_colher_rc.sh:470`, `bin/acorda.py:636`

- **Legado pelo gatilho.** A reserva era consultada pelo par exato, e o consumo legado aceitava apenas a comparação de horários. Agora o `LANCADO` legado sem `FIM` impede nova partida pelo mesmo gatilho e devolve a obra à sessão. Com plano armado, o consumo exige vínculo com o recibo. A passagem lê as pendências, e o juiz lê o consumo e a devolução. `bin/rc_sem_colher.py:487`, `bin/rc_sem_colher.py:640`, `bin/rc_sem_colher.py:740`, `bin/rc_sem_colher.py:796`, `bin/rc_sem_colher.py:836`, `bin/rc_sem_colher.py:1095`, `bin/acorda.py:563`
- **Baixa sem identidade.** A baixa aceitava a reserva de três campos e podia tomar a lease da pasta substituta. Agora valida `dispositivo:inode` sob `lanca.lock`, antes de abrir a etapa ou escrever `FIM`. Identidade ausente ou inválida retorna rc 1 com motivo. O leitor do `FIM` e a reconciliação também leem a trilha. `bin/acorda.py:377`, `bin/acorda.py:419`, `bin/acorda.py:476`, `bin/acorda.py:484`, `bin/acorda.py:502`, `bin/acorda.py:634`

No ensaio focado com fixtures em `pistas/`, a base deu um GO pelo lançador alternativo e aceitou a baixa sem inode com rc 0. Os dois casos passaram com a correção, incluindo o outro gatilho elegível e a baixa com inode após soltar a lease. Cada mutante abaixo falhou na assertiva indicada, e os três patches passaram em `git apply --check`. Suíte completa e ocorrência em produção [nao verificado]. `bin/tests/test_colher_rc.sh:1324`, `bin/tests/test_colher_rc.sh:1332`, `bin/tests/test_colher_rc.sh:1354`, `bin/tests/test_colher_rc.sh:1365`, `bin/tests/test_colher_rc.sh:1371`

**Mutante 1.** Retira a recusa pelo gatilho. `lancado_legado_por_gatilho` detecta o GO pelo outro lançador. `bin/tests/test_colher_rc.sh:1354`

```diff
diff --git a/bin/rc_sem_colher.py b/bin/rc_sem_colher.py
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -737,9 +737,6 @@
                     motivo = self._diagnostico(t.fim[0], t.motivo, t.reserva[2]) or f'executor encerrou com rc={t.fim[0]}'
                 self.devolvidos[obra] = rc, motivo
                 return None
-            if self._rel(rc) in self._gatilhos_legados:
-                self.devolvidos[obra] = rc, 'LANCADO legado sem FIM'
-                return None
             reserva = self._reservado(rc, lanca, foto, retry=recusa is not None)
             if self.trilha.incompleta or reserva or rc.parent.parent in self._reservas_abertas:
                 if not recusa and rc.parent.parent not in self._reservas_abertas and not (reserva and reserva.legado):
```

**Mutante 2.** Restaura o consumo legado pela hora. `lancado_legado_por_gatilho` acusa a ausência do recibo verde novo no juiz. `bin/tests/test_colher_rc.sh:1365`

```diff
diff --git a/bin/rc_sem_colher.py b/bin/rc_sem_colher.py
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -793,7 +793,7 @@
         tentativas = self.trilha.tentativas.get((self._rel(rc), self._rel(lanca)), ())
         return (foto is not None and _zero(foto[2]) and float(foto[0] / 10**9) == mtime
                 and (self._lancamento(rc, lanca, plano_publicado[2], self._proximos[p][2], foto) is not None
-                     or any(t.legado and self._mesmo_recibo(t, foto) for t in tentativas)))
+                     or any(t.legado and t.lancado_em >= int(mtime) for t in tentativas)))
 
     def vai_consumir(self, caminho):
         """180 s a partir do plano na cabeca ou do recibo elegivel no elo."""
```

**Mutante 3.** Retira a exigência de identidade na baixa. `baixa_sem_inode` recebe rc 0 com a lease original ainda viva. `bin/tests/test_colher_rc.sh:1324`

```diff
diff --git a/bin/acorda.py b/bin/acorda.py
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -481,10 +481,6 @@
             if not tentativas or not tentativas[-1].aberta:
                 raise ValueError('par sem reserva aberta')
             t = tentativas[-1]
-            inode = t.reserva[3] if len(t.reserva) == 4 else ''
-            if (not re.fullmatch(r'(?:0|[1-9][0-9]{0,19}):[1-9][0-9]{0,19}', inode)
-                    or max(map(int, inode.split(':'))) >= 2**64):
-                raise ValueError('reserva sem dispositivo:inode valido')
             inicio, leitor, inicio_leitor = t.processos or ('?', '', '?')
             for pid, ini in ((t.pid, inicio), (leitor, inicio_leitor)):
                 if pid.isdigit() and int(pid) and _estado_pid(pid, ini, baixa=True) in ('vivo', 'incerto'):
@@ -499,7 +495,7 @@
                     if etapa.resolve() != etapa or not ADM._tenta(lease) or not ADM._mesmo_inode(lease, etapa):
                         raise ValueError('lease da etapa viva ou incerta')
                     atual = _inode(os.fstat(lease))
-                if inode != atual and _flock_no_inode(inode):
+                if len(t.reserva) == 4 and t.reserva[3] != atual and _flock_no_inode(t.reserva[3]):
                     raise ValueError('lease do diretorio reservado ainda viva')
                 trilha.seek(0, os.SEEK_END)
                 detalhe = f'{t.pid or "0"} ? {time.time_ns()} - origem=manual justificativa={motivo.encode().hex()}'
```

## 17/12 14:52 · sessao eb4aa2c9f421 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: vincular o placar à cópia e à trilha da vaga | onde: bin/codex_runner_compara.py:604

**BLOQUEIO — 0.** Nos 40 casos cobertos, não encontrei caminho em que o comparador marque `IGUAL` apesar de uma diferença nas guardas 1 e 2. Ele confronta rc, saídas, marcador, chamadas ao executor, argv, timeout, afinidade e artefatos. O `124` é injetado pela fixture. O vencimento real do timeout fica [nao verificado]. (`bin/codex_runner_compara.py:85`, `bin/codex_runner_compara.py:506`, `bin/codex_runner_compara.py:515`, `bin/codex_runner_compara.py:529`, `x_4_matriz_e_red.txt:4`)

**Decisão 1 — os quatro itens foram cumpridos.**

| Item | Prova |
|---|---|
| Executor | Confere o caminho resolvido antes da primeira invocação e chama o falso pelo caminho absoluto. A sentinela fica ausente na cura e aparece no mutante com a mesma recusa. `bin/codex_runner_compara.py:275`, `bin/codex_runner_compara.py:979` |
| Fora do Git | Retorna rc 3 antes da fixture. A sonda registrou 47 `NAO EXECUTADO` na matriz inteira e dois na seleção de dois casos, com a pasta vazia nas duas provas. `bin/codex_runner_compara.py:572`, `bin/codex_runner_compara.py:588`, `x_4_matriz_e_red.txt:1` |
| RED do replay e do `LOGD` | Com fixtures completas e tetos próprios de 5 s e 15 s, as guardas recusam sem escrita nem registro de chamada. O mutante do replay grava a resposta e registra uma chamada. O de `LOGD` grava `limite.log`, registra uma chamada e retorna 75. `bin/codex_runner_compara.py:802`, `bin/codex_runner_compara.py:830`, `bin/codex_runner_compara.py:963`, `bin/codex_runner_compara.py:972`, `x_4_matriz_e_red.txt:2` |
| Tipo do artefato | `lstat` distingue ausência de diretório. O diretório indevido `exec.jsonl` deu `DIVERGENTE`, rc 2 e zero chamadas dos dois lados. `falha_abre_limite` exige o diretório plantado nos dois lados. `bin/codex_runner_compara.py:346`, `bin/codex_runner_compara.py:422`, `bin/codex_runner_compara.py:536`, `x_4_matriz_e_red.txt:17` |

- **Isolamento.** No caminho normal inspecionado, o wrapper encontra o replay no `PATH` da fixture e o runner recebe o falso por caminho conferido. A vaga e o `LOGD` derivam do repositório descartável. Os REDs de isolamento atravessam o limite do caso de propósito, para outro destino dentro da mesma pasta descartável. Não encontrei chamada ao CLI real, tomada de vaga viva ou escrita fora dessa pasta. (`bin/codex_runner_compara.py:214`, `bin/codex_runner_compara.py:242`, `bin/codex_runner_compara.py:329`, `bin/codex_runner_compara.py:874`, `bin/codex_runner_compara.py:1006`, `bin/codex_runner_compara.py:1013`, `bin/codex_runner.py:384`, `bin/codex_pergunta.sh:672`)
- **Placar.** Os sete casos marcados com `guarda` passam pelo wrapper, pulam o runner e entram em `NAO COBERTO`. O anexo registra 40 iguais, zero divergentes, sete não cobertos, zero não executados, 16 controles sem falha e 40 mutantes de runner mortos. (`bin/codex_runner_compara.py:102`, `bin/codex_runner_compara.py:495`, `bin/codex_runner_compara.py:543`, `bin/codex_runner_compara.py:610`, `x_4_matriz_e_red.txt:2`, `x_4_matriz_e_red.txt:19`)

**FILA — 1. Fechar a evidência da rodada.** O comparador imprime o caminho da fixture e filtra `vagas.log` por obra e PID. O extrato traz `+1` no RED e `+0` na matriz, sem as linhas `VAGA`. Caminho, autoria e par `abriu`/`fechou` da rodada [nao verificado]. A cópia está sem metadados Git e o blob lido começa com `096cbf8de1`, enquanto o índice do patch traz `96cbf8de1`. O vínculo do placar ao commit pedido [nao verificado]. (`bin/codex_runner_compara.py:477`, `bin/codex_runner_compara.py:604`, `x_4_matriz_e_red.txt:6`, `x_4_matriz_e_red.txt:16`, `x_1_diff.patch:2`)

**Próxima fatia — guarda 3, só em cópia.**

- **Guardas.** Montar o prompt no runner a partir da pergunta e dos caminhos resolvidos, preservar a ordem dos anexos, usar envelope falso, raspar com o leitor existente e reproduzir o corte de 300.000 bytes. Comparar os bytes no executor falso. (`bin/codex_pergunta.sh:125`, `bin/codex_pergunta.sh:162`, `bin/codex_pergunta.sh:873`, `bin/codex_pergunta.sh:888`, `bin/codex_runner_compara.py:497`)
- **CENSO FECHADO.** O envelope fornece a saída, o montador grava o bruto e o prompt, e `raspar_publico.py` lê a lista de nomes e o bruto e grava o raspado. O executor falso consome o prompt e registra stdin. O comparador lê esse registro. (`bin/codex_pergunta.sh:873`, `bin/codex_pergunta.sh:913`, `bin/raspar_publico.py:19`, `bin/raspar_publico.py:40`, `bin/codex_runner_compara.py:315`, `bin/codex_runner_compara.py:451`)
- **RED.** Trocar a ordem de dois anexos, pular a raspagem ou alterar um byte do corte deve mudar o stdin observado. Falha do envelope ou da raspagem deve dar rc 4 e zero chamadas. A troca do wrapper segue condicionada ao aval do Ronald. (`bin/codex_pergunta.sh:878`, `bin/codex_pergunta.sh:880`, `bin/codex_pergunta.sh:884`, `bin/codex_runner_compara.py:455`, `x_5_decisao_laco.md:3`)

## 17/12 14:51 · sessao 8dbb9c38882d · PORTA-DO-EXPORT-SEM-BECO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda somente leitura da competência 11 na sombra | onde: app/folha/porta_export.py:717

## 1. Entrada de obra

- **Já faz?** O código já identifica o dia de HE que exige decisão do admin. Hoje, com `he_pendente_trava_export` ligado, esse dia soma uma falha da empresa. `classificar_export` ainda pode devolver `entra` para essa pessoa, pois a cadeia de motivos termina em `nao_homologado`. O aval muda o ponto onde o efeito se aplica, da empresa para o colaborador. `app/folha/porta_export.py:205`, `app/folha/porta_export.py:717–727`, `app/folha/export.py:1093–1107`, `x_1_aval.txt:1`.
- **Quanto afeta?** A função real é `dias_acima_do_limite_sem_decisao(pendencias, limite, estados)`. Cada par devolvido conta um dia-colaborador. O número de IDs distintos dá os colaboradores. O aval menciona 18 dias da sonda das 14:36, mas o anexo fornecido traz apenas o aval. Quantidade medida de colaboradores, linhas por empresa, situação dos cadastros e efeito no TXT da 11 ficam **[nao verificado]**. A ENTRADA-DE-OBRA exige essa medida antes de concluir a abertura pelo critério de impacto. `app/folha/porta_export.py:205–242`, `CLAUDE.md:233–237`, `x_1_aval.txt:1`.
- **Cabe na origem?** Sim. O motivo entra em `classificar_export` e sua contribuição para `falhas_proprias` sai de `medir`. O cadastro pode alterar o alcance da regra, mas nenhum ajuste cadastral ou aviso produz hoje o resultado “reter esta pessoa e exportar as demais”. `app/folha/export.py:876–883`, `app/folha/views.py:185–190`, `app/folha/porta_export.py:723–727`, `app/docs/LEIS.md:59–61`, `x_1_aval.txt:1`.

O hash é o informado no pedido. A cópia disponível não tem metadados Git consultáveis. Correspondência com o hash e com a `main` **[nao verificado]**.

## 2. Os dois caminhos

| Caminho | Onde passa |
|---|---|
| **Do juiz ao TXT** | O POST `folha:gerar_txt` toma a trava de entrega, consulta `abrir_a_porta` e, se liberado, apura os fechamentos em leitura. Passa os objetos e os abertos gravados a `classificar_export`. Os mesmos itens alimentam o carimbo de aprovação e `montar_linhas_export`, que só monta para IDs `entra`, com fechamento em `STATUS_NO_TXT`. A view valida o layout, entrega os bytes e registra `ExportacaoDominio`. `app/folha/urls.py:21`, `app/folha/views.py:105–138`, `app/folha/views.py:181–225`, `app/folha/views.py:234–269`, `app/folha/export.py:799–856`. |
| **Da medição à recusa da empresa** | `medir` percorre os `entra`, lê o espelho e coleta `he_pendente` por ponta. Após o laço, lê o estado em lote e obtém `_he_trava_dias`. **A soma ocorre em `falhas_proprias`, nas linhas 723–727**, condicionada ao cadastro. `falhas` acrescenta `cartao_x_txt`. O selo chama `concluir`, que grava o carimbo da tentativa. `estado_da_porta` exige o carimbo de hoje, da empresa, competência e tentativa concluída. Valor positivo dá `DIVERGENTE`, e o POST recebe a recusa de `conferir`. `app/folha/porta_export.py:530–556`, `app/folha/porta_export.py:713–727`, `app/folha/porta_export.py:798–800`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219–220`, `app/folha/porta_export.py:1274–1318`, `app/folha/porta_export.py:1393–1471`, `app/folha/views.py:133–140`. |
| **Estado da decisão de HE** | `gestao_he.estado_por_dia` lê `DecisaoHE.objects.vigentes()` para o conjunto de IDs e as datas inclusivas. A chave é `(id, 'AAAA-MM-DD')`. A ausência de decisão vigente deixa a chave ausente, e tanto `autorizado` quanto `nao` retiram o dia do resultado do predicado. O estado gravado no retrato é a foto da lavratura. `app/ponto/services/gestao_he.py:69–107`, `app/ponto/models.py:1315–1320`, `app/folha/porta_export.py:225–242`. |

**Import e custo.** A dependência volta de `export.classificar_export` para `porta_export` se o juiz importar o predicado de HE. A volta existente está no import local de `classificar_export` dentro de `medir`. Mantenha essa fronteira local e chame as funções de coleta e predicado, sem chamar `medir` de dentro do juiz, o que voltaria ao classificador por execução. Um `espelho_do_colab` dentro do laço acrescenta uma apuração completa por candidato e o montador ainda consulta os estados uma vez por espelho com pontas. Na comparação da porta já há dois espelhos completos por colaborador. `app/folha/porta_export.py:2–12`, `app/folha/porta_export.py:155–242`, `app/folha/porta_export.py:389–395`, `app/folha/porta_export.py:530–537`, `app/ponto/services/espelho.py:943–957`, `app/ponto/services/espelho.py:1250–1319`.

**Lote.** Feche primeiro o universo pelos motivos atuais. Reaproveite os dias do espelho quando o ato já os tiver e passe a carga ao juiz. Colete as pontas uma vez por candidato quando precisar da leitura viva, faça **uma** chamada a `estado_por_dia(ids, ini, fim)` fora do laço e compartilhe o mapa com a montagem que já consulta estados. Passe o resultado por colaborador aos consumidores do mesmo ato, inclusive a `medir`, para a lista de HE sobreviver ao filtro `status != 'entra'`. A consulta de estados em lote já existe. Uma carga viva de espelhos para toda a empresa que elimine a apuração individual **[nao verificado]**. O retrato de HE serve às telas, mas sua defasagem torna insuficiente usá-lo sozinho no POST de geração. `app/folha/export.py:876–903`, `app/folha/porta_export.py:530–537`, `app/folha/porta_export.py:713–722`, `app/ponto/services/espelho.py:948–957`, `app/ponto/services/gestao_he.py:69–96`, `app/ponto/views.py:902–910`, `app/folha/views.py:181–187`.

## 3. Censo dos pontos de leitura e escrita

| Ponto | Escrita ou leitura |
|---|---|
| **Motivo do TXT e motivo de espelho** | `classificar_export` escreve `status`, `motivo` e `detalhe` do item. `motivos_retencao_celula` e `_dias_sem_decisao` produzem os motivos internos de célula. `recalcular_fechamento_mes` materializa `motivos_espelho` em `FechamentoMensal`. O motivo de HE pertence ao item do export. `app/folha/export.py:952–965`, `app/folha/export.py:980–1007`, `app/folha/export.py:1084–1107`, `app/folha/export.py:1311–1347`, `app/folha/export.py:1412–1454`, `app/ponto/services/fechamento.py:1313`, `app/ponto/services/fechamento.py:1412`. |
| **Tela da folha e PDF dos retidos** | `MOTIVO_RH`, `preview_exportacao`, `raiox_export`, `previa_proposta` e `retidos_pdf` leem o motivo. O agrupamento é aberto a chaves novas. A notificação do download seleciona só `furo_espelho`, e o PDF corta o detalhe em 220 caracteres. Ambos precisam levar os casos de HE completos pela representação de dias publicada pelo juiz. `app/folha/views.py:15–24`, `app/folha/views.py:226–229`, `app/folha/views.py:271–274`, `app/folha/views.py:318–398`, `app/folha/views.py:577–604`, `app/folha/views.py:721–798`, `app/folha/views.py:845–846`, `app/folha/previa.py:40–44`, `app/folha/previa.py:100`, `app/folha/retidos_pdf.py:30–42`, `app/folha/retidos_pdf.py:90–95`. |
| **Portas de retenção** | `PORTAS_POR_MOTIVO`, `telas_da_retencao`, `publicacao_da_retencao`, `link_da_publicacao` e `portas_da_retencao` transportam motivo e destino. `tarefa_do_dia.publicacao_do_bloqueio` lê o motivo e o dono para publicar a ação agregada. A HE precisa publicar o endereço focado por dia. A publicação agregada atual carrega o ID da empresa ou da pessoa. `app/folha/portas_retencao.py:39–76`, `app/folha/portas_retencao.py:287–311`, `app/folha/portas_retencao.py:317–360`, `app/chamados/services/tarefa_do_dia.py:1217–1232`. |
| **`fora_da_folha`** | `dias_que_seguram` agrupa qualquer motivo, mas abre a leitura diária apenas para `furo_espelho`. `quantidade_dias_retidos` lê dias do furo ou da lista de férias. `fora_da_folha` publica os dias e ações, e `o_que_segura` lê o item e produz a lista individual. A HE precisa entrar com os dias já julgados e a própria porta de decisão. `app/folha/fora_da_folha.py:147–187`, `app/folha/fora_da_folha.py:217–258`, `app/folha/fora_da_folha.py:308–343`. |
| **Retrato** | `montar_linhas` lê a lista uma vez e projeta motivo, fio, tipo, saldo, datas e ações. `_fio_cru` já atribui `admin` a bloqueio fora do furo e da rescisão. `TIPO_POR_MOTIVO` é exaustivo e o rótulo vem de `MOTIVO_RH`. `lavrar_retrato_folha --apply` escreve `RetratoFolha.linhas`. Lista, drawer, Raio-X e PDFs leem a projeção. `app/folha/retrato_folha.py:78–111`, `app/folha/retrato_folha.py:247–265`, `app/folha/retrato_folha.py:388–430`, `app/folha/retrato_folha.py:1068–1118`, `app/folha/retrato_folha.py:1214–1265`, `app/folha/management/commands/lavrar_retrato_folha.py:69–78`, `app/folha/views_retrato.py:194`, `app/folha/views_retrato.py:292`, `app/folha/views_retrato.py:446`, `app/folha/views_retrato.py:535`. |
| **Fechamento e relatórios** | A lista do fechamento traduz motivos em `_MOTIVO_NA_TELA`. Um código novo hoje cairia na pílula de furo, embora `motivo_juiz` preserve o valor original. O ranking e seu PDF leem o motivo na coluna Folha. `views_pend` tem uma lista própria de **cadastro**, e HE pertence à decisão do admin. Validação do PDF, comparadores cartão × TXT e PDF × espelho, e `dias_em_aberto` leem a elegibilidade. Os botões de aprovação leem `travas_aprovacao`. `app/ponto/services/fechamento_lista.py:22–41`, `app/ponto/services/fechamento_lista.py:70–76`, `app/templates/ponto/_fech_linha.html:15–20`, `app/relatorios/views.py:1719–1741`, `app/templates/relatorios/ranking_furos.html:78`, `app/relatorios/views_pend.py:48–66`, `app/folha/validacao_pdf.py:61–66`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:53`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:58`, `app/ponto/services/dias_em_aberto.py:107`, `app/ponto/views.py:1313–1320`, `app/ponto/views.py:1431–1434`, `app/ponto/views.py:1529–1530`. |
| **Vigias, carimbos e ESTADO** | `vigia_txt` lê `status` e `motivo` para explicar diferenças. `vigia_pausa` lê a retenção de célula. `vigia_retido_calado` lê o retrato e o dono. `vigia_fio.censo_alcance` lê dias e `desligados_retidos`, hoje restrito a `furo_espelho`, e `vigiar_fio_morto` carimba. O ESTADO lê esse carimbo pelo `fio_estado` e as recusas da empresa por `recusa_estado`. Assim, a HE precisa aparecer com ação publicada no retrato, e uma retenção individual de HE deixa de gerar recusa crítica da empresa. `app/folha/services/vigia_txt.py:101–116`, `app/folha/services/vigia_txt.py:231–232`, `app/folha/services/vigia_pausa.py:48`, `app/folha/vigia_retido_calado.py:53–88`, `app/chamados/services/vigia_fio.py:584–587`, `app/chamados/management/commands/vigiar_fio_morto.py:303`, `bin/gerar_estado.py:237–256`, `bin/fio_estado.py:190–193`, `bin/recusa_estado.py:59–75`, `app/folha/porta_export.py:1110–1121`. |
| **Demais consumidores do veredito** | Prontidão e mensageria agrupam motivos dinamicamente. Simulação e comandos de diagnóstico leem o veredito ou montam o TXT pela mesma autoridade. São pontos para conferir efeito de universo e custo. `app/inteligencia/calculadores.py:208–232`, `app/inteligencia/calculadores.py:269–294`, `app/api/views_mensageria.py:257–301`, `app/folha/management/commands/simular_folha.py:133–146`, `app/folha/management/commands/regerar_txt_dominio.py:90`, `app/ponto/management/commands/e6_oraculo.py:309`, `app/ponto/management/commands/folga_que_sumiu.py:82`, `app/ponto/management/commands/celula_veredito_velho.py:103`, `app/ponto/management/commands/diff_reclassificar_partido.py:177`, `app/ponto/management/commands/desvio_o68b.py:191`, `app/ponto/management/commands/aplicar_09_corte_b.py:211`. |
| **Testes que fecham o vocabulário** | A partição de motivos e aptos e o texto para motivo novo estão em `test_classificar_export`. A cadeia está em `test_contrato_export_um_juiz`. `MotivoExaustivoTest` cruza as atribuições do juiz com o mapa do retrato. Há selos de rótulos/destinos, tique do fechamento e mapa de motivos diários de célula. Os selos B1/O214 cobrem o cadastro e o predicado e precisam passar a distinguir retenção da pessoa de falha da empresa. `app/folha/tests/test_classificar_export.py:101–125`, `app/folha/tests/test_contrato_export_um_juiz.py:194`, `app/folha/tests/test_retrato_folha_quadros.py:256–332`, `app/folha/tests/test_codigo_dominio_invalido.py:163–200`, `app/folha/tests/test_retrato_destinos_no_core.py:145`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:314`, `app/folha/tests/test_retrato_por_que_por_dia.py:1086–1110`, `app/ponto/tests/test_fech_tique_pelo_juiz.py:51`, `app/folha/tests/test_b1_portao_he_nasce_desligado.py:24–44`, `app/folha/tests/test_b1_portao_he_nasce_desligado.py:90–97`, `app/folha/tests/test_o214_item3_trava_export.py:56–138`, `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:103–124`. |

**Censo exato das chaves HE.**

- **`he_pendente` no retorno da porta.** `medir` escreve a lista bruta e a usa para formar `he_pendente_trava_dias`. `lavrar` copia as duas listas e `he_pendente_trava` ao carimbo. `conferir` cruza as listas para a antiga recusa. O selo agregado lê as chaves, conta o comprimento das listas e exibe seus rótulos. O ESTADO da porta lê o valor do carimbo e a recusa crítica. `app/folha/porta_export.py:556`, `app/folha/porta_export.py:717–727`, `app/folha/porta_export.py:781–788`, `app/folha/porta_export.py:838–843`, `app/folha/porta_export.py:894–907`, `app/folha/porta_export.py:1424–1431`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:124–125`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:238–257`, `bin/recusa_estado.py:59–75`.
- **`he_pendente` como chave do retrato de HE.** O lavrador e a relavra escrevem pelo serviço `he_pendente_lavrado`. Leem o retrato a Gestão de HE, seu PDF e seus lotes, a Central de Relatórios e o vigia `recusar_ponta_pequena`. O placar consulta `fotos_paradas`. `app/ponto/services/he_pendente_lavrado.py:27`, `app/ponto/services/he_pendente_lavrado.py:236–257`, `app/ponto/services/he_pendente_lavrado.py:285–317`, `app/ponto/management/commands/lavrar_he_pendente.py:29`, `app/ponto/views.py:810`, `app/ponto/views.py:943`, `app/ponto/services/gestao_he.py:426–429`, `app/ponto/services/gestao_he.py:483–492`, `app/relatorios/views.py:43–50`, `app/ponto/management/commands/recusar_ponta_pequena.py:42–75`, `bin/placar_code.sh:188–191`.
- **`he_pendente_trava_export`.** Os dois usos de negócio na cópia estão em `medir`, na soma e no booleano publicado. O inventário cadastral descreve esse consumo. O modelo e a migração declaram o default, e o `EmpresaAdmin` oferece a edição genérica. B1, O214 e o teste do selo referenciam o contrato. `app/folha/porta_export.py:727`, `app/folha/porta_export.py:788`, `app/core/configuracao_efeito.py:234–235`, `app/colaboradores/models.py:108–115`, `app/colaboradores/migrations/0053_empresa_he_pendente_trava_export.py:15–16`, `app/colaboradores/admin.py:7–19`, `app/folha/tests/test_b1_portao_he_nasce_desligado.py:24`, `app/folha/tests/test_o214_item3_trava_export.py:4`, `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:124`.

## 4. Leis, cadastro e contrato de entrada

- **L-097 e O214.** Preserve a janela, a vigência, o tratamento de feriado e a leitura das decisões que a regra já aplica. O O214 separa dia pequeno do dia do admin com `minutos_do_dia > limite`, incluindo o limite zero. O aval transcrito emenda o efeito do item 2 da L-097 sobre o export. `app/docs/LEIS.md:117`, `app/docs/BACKLOG.md:1330`, `app/ponto/portas/he.py:297–313`, `x_1_aval.txt:1`.
- **Destino do cadastro.** **Fica.** B1 manda o portão nascer desligado por cadastro. O214 item 3 mantém o cadastro e delimita quais dias podem produzir o efeito. O aval emenda o alcance desse efeito. Ligado, a pendência retém a pessoa até decisão. Desligado, segue medida e a pessoa permanece elegível por HE. A L-006 exige que o cadastro tenha leitor. Atualize a descrição do campo e do inventário para esse sentido. `app/docs/PROMPTS.md:300`, `app/docs/BACKLOG.md:1330`, `app/docs/LEIS.md:64`, `app/colaboradores/models.py:108–115`, `app/core/configuracao_efeito.py:234–235`, `x_1_aval.txt:1`.
- **Dono e exclusões.** A decisão é do admin pela L-099 e pelo aval. A `LEI-DESLIGADO-NAO-TRAVA` exclui o desligado da retenção por dia, usando `esta_desligado`; a saída pelo módulo de rescisão continua regida pela data de demissão e pela janela. Na competência entregue, o novo crivo de HE fica fora do caminho do acervo. O K6 identifica a entrega pela existência de TXT vigente. `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:740`, `app/colaboradores/services/desligamento.py:26–44`, `app/folha/export.py:54–62`, `app/folha/export.py:975–985`, `app/folha/export.py:668–707`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:160–161`, `x_1_aval.txt:1`.
- **Fonte, unidade, universo e chave.** Comece pelos colaboradores que passariam pelos motivos existentes da empresa e competência. Use `dia['he_fora_da_janela']` do espelho e as datas legíveis dentro de `janela_fechamento`, inclusive ambas as bordas. O total em **minutos inteiros** vem de `minutos_fora_do_dia`, somando as pontas. Exclua dia sem ponta, fora da janela ou sem data legível, dia até o limite, decisão vigente e desligado. A janela desativada, ou ainda fora da vigência, deixa a coleção vazia no montador. A chave é `(colaborador_id, dia ISO)`, dentro do recorte empresa/competência. `app/folha/porta_export.py:178–242`, `app/folha/porta_export.py:530–556`, `app/ponto/janelas.py:66–69`, `app/ponto/services/he_pendente_lavrado.py:58–71`, `app/ponto/services/espelho.py:736–768`, `app/ponto/services/espelho.py:810`, `app/docs/BACKLOG.md:740`.
- **Mensagem.** Nome completo de `item['nome'] = colab.nome`, dia da chave devolvida pelo predicado e minutos de `minutos_do_dia` da coleta. Use o endereço já emitido no espelho, `/ponto/gestao-he/?empresa=<id>&mes=<competência>&ano=<ano>&colab=<id>&dia=AAAA-MM-DD#foco-he`. `colab` aceita dígitos e recorta a lista. `dia` depende de `colab` e dá foco à célula. O mês e o ano são os da competência do dia, pelo fim da janela. A abertura exige `ver_folha` ou `autorizar_he`, e a ação de decisão exige `autorizar_he`. `app/folha/export.py:952–955`, `app/folha/porta_export.py:196–201`, `app/config/urls.py:29`, `app/ponto/urls.py:17`, `app/ponto/views.py:172–184`, `app/ponto/views.py:919–963`, `app/ponto/views.py:984`, `app/templates/ponto/gestao_he.html:261–263`.

## 5. Matriz de RED pela porta real

Use o POST `folha:gerar_txt`, o bloco `folha:estado_da_porta` e o preview da mesma empresa e competência. Prepare a medição pela porta e use a porta real de HE para os atos de decisão. Os casos de `sim`, `nao` e limite também são controles do predicado que já existe. `app/folha/urls.py:21–26`, `app/folha/tests/test_porta_sem_beco.py:58–69`, `app/folha/tests/test_porta_sem_beco.py:385–402`, `app/ponto/views.py:507–548`, `app/folha/tests/test_o214_item3_trava_export.py:56–126`.

| Caso | Asserção na porta |
|---|---|
| Um pendente e outros elegíveis | Com cadastro ligado e as demais conferências verdes, a porta libera. O TXT contém os demais, e o motivo próprio traz nome completo, dia, minutos e link da pessoa retida. A HE soma zero em `falhas_proprias`. `app/folha/porta_export.py:723–727`, `app/folha/views.py:234–241`, `x_1_aval.txt:1`. |
| Decidido **sim** | Autorize pelo ato de HE. Na próxima geração elegível, a pessoa volta pelo mesmo juiz e o dia some da retenção. `app/ponto/views.py:507–548`, `app/ponto/portas/he.py:214–251`, `app/folha/porta_export.py:232–242`, `x_1_aval.txt:1`. |
| Decidido **não** | Registre ciência pela porta. A pessoa volta à elegibilidade pelo mesmo juiz, e a recusa fica registrada como decisão. `app/ponto/views.py:554–573`, `app/ponto/portas/he.py:214–228`, `app/folha/porta_export.py:225–242`, `x_1_aval.txt:1`. |
| Até o limite | Teste 14 e 15 min com limite 15. A HE não retém a pessoa, mesmo antes da recusa automática. `app/ponto/portas/he.py:297–313`, `app/docs/BACKLOG.md:1330`. |
| Duas pontas no dia | Com 8 + 8 min e limite 15, a lista mostra um dia com 16 min, uma pessoa retida e zero falha empresarial de HE. `app/ponto/services/he_pendente_lavrado.py:58–71`, `app/folha/porta_export.py:232–242`, `x_1_aval.txt:1`. |
| Janela

[truncado em 20000 de 31960 caracteres]

## 17/12 14:50 · sessao efaf12ce822b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: receber a medição da competência 11 na sombra | onde: app/docs/BACKLOG.md:2900

O aval `REAPONTA-SEM-PAR-1712-1435` liberou a obra da dependência da PAR e manteve a medição do item 2 como condição para o construtor começar. A cópia registra a medição em andamento. Resultado da competência 11 [nao verificado]. [x_4_aval.txt:1] [app/docs/RELATO.md:13682]

O controle `540/0/540` também está [nao verificado]. Ele exige a porta real com banco de teste, e esta volta veda acesso a banco. Nenhum arquivo foi alterado, nenhuma linha do motor foi tocada e a cura, o RED e os mutantes ficam pendentes. [x_1_escopo.md:1] [app/docs/PROMPTS.md:3916] [nao verificado]

LEI-AKITA padrao=Single Writer Principle. Uma função apura o intervalo do dia e publica o déficit inteiro no período após o último vão reconhecido. [app/docs/LEIS.md:154]

## 17/12 14:49 · sessao 8017cefb00fd · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificação pelo opus | onde: app/folha/fora_da_folha.py:266

A lavra lê a tranca do dia na carga `_cg` já aberta para os retidos. O leitor consulta `_trancado` em memória e levanta `ValueError` para um par fora da carga. Dia trancado e competência entregue seguem sem orientação gravada. [Lavra](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/fora_da_folha.py:224) · [Carga](/home/ronald/wt-codex-bo-deise-destrava-144417/app/chamados/services/tarefa_do_dia.py:708) · [Casos da lavra](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_bo_deise_destrava.py:302)

- **RED na cópia inicial.** O teste novo encontrou `AttributeError` pela ausência de `dia_trancado`. No selo L-129, dois casos falharam pelo import direto e o caso que verifica o uso da carga e da porta passou. [Teste novo](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_bo_deise_destrava.py:313) · [Selo L-129](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:79) [nao verificado]
- **Execução local.** Passaram os 16 testes do BO, os 39 casos de E3 e OS6 e os três casos do selo L-129. Executei o selo com `unittest.TestCase` como dublê de `django.test.SimpleTestCase`. Suíte integral com Django [nao verificado]. [BO](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_bo_deise_destrava.py:81) · [E3](/home/ronald/wt-codex-bo-deise-destrava-144417/app/chamados/tests/test_e3_r3_c6_sem_banco.py:61) · [OS6](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_os6_botao_do_dia_c2.py:240) · [Selo L-129](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:77) [nao verificado]

### Diff da cura

```diff
diff --git a/app/chamados/services/tarefa_do_dia.py b/app/chamados/services/tarefa_do_dia.py
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -704,6 +704,13 @@
             if (cid, dia) not in self._inst:
                 self._inst[(cid, dia)] = instancias_do_turno(self.grade(cid)[0].get(dia), self._marcos_do_dia(cid, dia))
             return self._inst[(cid, dia)]
+
+        def dia_trancado(self, colab, dia):
+            """Devolve a tranca lida no lote para este colaborador e dia."""
+            cid = getattr(colab, 'pk', colab)
+            if cid not in self._cadastro or not (self.ini <= dia <= self.fim):
+                raise ValueError('CargaDaTarefa: tranca do colaborador %s no dia %s fora da carga' % (cid, dia))
+            return (cid, dia) in self._trancado
 
         def tarefa(self, colab, dia):
             """LU-03: memo da janela por colaborador; zero ou uma chamada plural ao calendario.
diff --git a/app/folha/fora_da_folha.py b/app/folha/fora_da_folha.py
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -217,20 +217,16 @@
     _u = dias_que_seguram(empresa, mes, ano, hoje=timezone.localdate(agora))
     itens, _entram, _fora_motivo, _ids_furo = _u['itens'], _u['entram'], _u['fora_por_motivo'], _u['furo']
     _colabs, _por_colab = _u['colabs'], _u['dias']
-    donos_folga, trancados = {}, set()
+    donos_folga = {}
     if com_motivos_por_dia:
         from escala.services.cadastro_realidade import folgas_indefinidas_do_mes
 
         donos_folga = folgas_indefinidas_do_mes(_colabs, _por_colab)
         if donos_folga:
-            from chamados.juizes import dias_trancados
             from folha.export import competencia_entregue
 
             if competencia_entregue(empresa.pk, mes, ano):
                 donos_folga = {}
-            else:
-                pares = [(_colabs[cid], dia) for cid, dias in donos_folga.items() for dia in dias]
-                trancados = {(c.pk, dia) for (c, dia), trancado in zip(pares, dias_trancados(pares)) if trancado}
     turnos_ferias = {}
     if com_itens and com_motivos_por_dia:
         turnos_ferias = {it['colaborador_id']: it['dias_do_turno_ferias_com_batida']
@@ -267,7 +263,7 @@
             _datas.append(_data)
             dono_folga = donos_folga.get(cid, {}).get(d['data'])
             if com_motivos_por_dia:
-                if dono_folga is not None and (cid, d['data']) not in trancados:
+                if dono_folga is not None and not _cg.dia_trancado(c, d['data']):
                     _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(dono_folga, empresa.pk, _data)
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
                 _publicacoes.append(_publicacao)
diff --git a/app/folha/tests/test_bo_deise_destrava.py b/app/folha/tests/test_bo_deise_destrava.py
--- a/app/folha/tests/test_bo_deise_destrava.py
+++ b/app/folha/tests/test_bo_deise_destrava.py
@@ -150,6 +150,7 @@
                 return tarefa_do_dia(c, dia)
 
             carga.return_value.tarefa = tarefa
+            carga.return_value.dia_trancado = lambda c, dia: dia in trancadas
             tem_acao = funcao('colaboradores/mixins.py', 'tem_acao')
             relogio = N(now=lambda: AGORA, localtime=lambda a: a, localdate=lambda a: a.date())
             consulta = Mock()
@@ -229,8 +230,6 @@
 
             with patch.dict(sys.modules, mods), \
                     patch.object(sys.modules['chamados.juizes'], 'ausencia_parcial_cobra_o_resto', create=True), \
-                    patch.object(sys.modules['chamados.juizes'], 'dias_trancados',
-                                 lambda pares: [dia in trancadas for _, dia in pares], create=True), \
                     patch.object(folha, 'dias_que_seguram', return_value=universo), \
                     patch.object(rf, '_causas_gravadas', return_value={}), \
                     patch.object(rf, '_informativo_rescisao', return_value={}):
@@ -311,6 +310,38 @@
             registro, = c.lavrar()['tarefas_retencao']
         self.assertNotIn('folga_do_mes', registro)
 
+    def test_tranca_da_carga_recusa_par_nao_lido(self):
+        class Janela:
+            def __init__(self, colaboradores, ini, fim):
+                self.ini, self.fim = ini, fim
+                self._colabs = {c.pk: c for c in colaboradores}
+
+        colab, sem_cadastro = N(pk=71), N(pk=72)
+        colaboradores = Mock()
+        colaboradores.select_related.return_value.in_bulk.return_value = {colab.pk: colab}
+        perguntas = Mock()
+        consulta = perguntas.filter.return_value.select_related.return_value.prefetch_related.return_value
+        consulta.order_by.return_value = []
+        juiz = Mock(return_value=[True, False])
+        tarefa = em_memoria('tarefa', 'chamados/services/tarefa_do_dia.py')
+        fatos = dict.fromkeys(('dec', 'retratada_depois', 'passivo', 'leituras', 'lavra', 'efeitos', 'fila'))
+        mods = {
+            'ponto.turnos': modulo('ponto.turnos', CargaDaJanela=Janela),
+            'django.db.models': modulo('django.db.models', Prefetch=Mock()),
+            'chamados.models': modulo('chamados.models', PerguntaDisputa=N(objects=perguntas),
+                                      DecisaoPergunta=N(objects=Mock())),
+            'colaboradores.models': modulo('colaboradores.models', Colaborador=N(objects=colaboradores)),
+            'chamados.juizes': modulo('chamados.juizes', dias_trancados=juiz),
+        }
+        with patch.dict(sys.modules, mods), patch.object(tarefa, '_fatos_das_perguntas', return_value=fatos):
+            carga = tarefa.carga_da_tarefa([colab, sem_cadastro], FOLGA, PARCIAL, AGORA)
+            for pessoa, dia in ((colab, FOLGA - dt.timedelta(days=1)), (colab, RESPOSTA), (sem_cadastro, FOLGA)):
+                with self.subTest(colab=pessoa.pk, dia=dia), self.assertRaises(ValueError):
+                    carga.dia_trancado(pessoa, dia)
+            self.assertIs(carga.dia_trancado(colab, FOLGA), True)
+            self.assertIs(carga.dia_trancado(colab, PARCIAL), False)
+        juiz.assert_called_once_with([(colab, FOLGA), (colab, PARCIAL)])
+
     def test_trancada_depois_da_lavra_perde_o_botao(self):
         with self.cena(FOLGA) as c:
             c.lavrar()
```

### Mutante A — gravar a orientação ignorando a tranca

`test_trancada_na_lavra_nao_ganha_orientacao` falhou porque `folga_do_mes` apareceu no registro do dia trancado. [Asserção](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_bo_deise_destrava.py:306)

```diff
diff --git a/app/folha/fora_da_folha.py b/app/folha/fora_da_folha.py
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -263,7 +263,7 @@
             _datas.append(_data)
             dono_folga = donos_folga.get(cid, {}).get(d['data'])
             if com_motivos_por_dia:
-                if dono_folga is not None and not _cg.dia_trancado(c, d['data']):
+                if dono_folga is not None:
                     _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(dono_folga, empresa.pk, _data)
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
                 _publicacoes.append(_publicacao)
```

### Mutante B — tratar par não lido como livre

`test_tranca_da_carga_recusa_par_nao_lido` falhou nos três subcasos pela ausência de `ValueError`: antes da janela, depois da janela e colaborador sem cadastro na carga. [Asserção](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_bo_deise_destrava.py:338)

```diff
diff --git a/app/chamados/services/tarefa_do_dia.py b/app/chamados/services/tarefa_do_dia.py
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -708,8 +708,6 @@
         def dia_trancado(self, colab, dia):
             """Devolve a tranca lida no lote para este colaborador e dia."""
             cid = getattr(colab, 'pk', colab)
-            if cid not in self._cadastro or not (self.ini <= dia <= self.fim):
-                raise ValueError('CargaDaTarefa: tranca do colaborador %s no dia %s fora da carga' % (cid, dia))
             return (cid, dia) in self._trancado
 
         def tarefa(self, colab, dia):
```

## 17/12 14:49 · sessao 4b565b792056 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os REDs e a suíte com Django | onde: app/ponto/services/esmeril_espelho.py:190

Os dez testes do arquivo passaram em memória, com a infraestrutura Django simulada e o motor, a composição e a regra de folgas da cópia. Na base e nos mutantes, os casos falharam pelos motivos abaixo. A suíte com Django real e a certificação por Code e Opus ficam [nao verificado]. `app/ponto/tests/test_esmeril_regua_por_dia.py:214`

- **A.** A base e M1 apuraram 120 minutos pelo vínculo desativado citado apenas no pad. A correção devolveu zero períodos. `app/ponto/tests/test_esmeril_regua_por_dia.py:223`
- **B.** A base e M2 classificaram 03, 05 e 07/12 como folga trabalhada. A correção classificou os três dias como trabalho, conforme a consulta sob demanda usada pela folha. `app/ponto/tests/test_esmeril_regua_por_dia.py:237` e `app/ponto/services/fechamento.py:944`
- **C.** A base e M3 engoliram as duas exceções de carga. A correção propagou ambas. A exceção no motor suprimiu A1 e A6 e preservou A5. `app/ponto/tests/test_esmeril_regua_por_dia.py:259`

## Diff da cópia

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
index 65436e2f8..85c5d344a 100644
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -184,8 +184,9 @@ def assinaturas_do_colab(c, ini, fim, so_escala=False, medida=None):
     from core.regua_cct import get_motor_cct
-    from escala.alimentacao import escalas_do_periodo, folgas_do_periodo
+    from escala.alimentacao import escalas_do_periodo
+    from ponto.calculador.nucleo import exige_memos
+    from ponto.services.fechamento import apurar_por_fatia
     from ponto.turnos import batidas_apuraveis, dias_com_ausencia_inteira_do_periodo
 
-    escalas = sorted(escalas_do_periodo(
-        c.pk, pad_ini, pad_fim, mais={cel.escala_geradora_id for cel in celulas_da_geometria.values()}),
-        key=lambda esc: esc.data_inicio)
+    geradoras = {cel.escala_geradora_id for cel in celulas.values() if cel.escala_geradora_id}
+    escalas = sorted(escalas_do_periodo(c.pk, ini, fim, mais=geradoras), key=lambda esc: esc.data_inicio)
     if escalas:
@@ -195,25 +196,20 @@ def assinaturas_do_colab(c, ini, fim, so_escala=False, medida=None):
             timezone.make_aware(datetime.datetime.combine(pad_fim, datetime.time.max))))
+        feriados = feriados_do_colab(c, primeiro_dia_batidas, pad_fim, celulas=celulas_da_geometria)
+        ausencias_inteiras = dias_com_ausencia_inteira_do_periodo(c, ini, fim)
+
+        def montar_motor(esc, fatia_ini, _fatia_fim):
+            motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=feriados)
+            exige_memos(motor)
+            motor.celulas_alimentadas = celulas_da_geometria
+            motor.dias_com_ausencia_inteira = ausencias_inteiras
+            return motor
+
         try:
-            from ponto.calculador.nucleo import exige_memos
-            from ponto.services.fechamento import apurar_por_fatia
-
-            feriados = feriados_do_colab(c, primeiro_dia_batidas, pad_fim,
-                                         vinculos=escalas, celulas=celulas_da_geometria)
-            folgas = folgas_do_periodo([esc.pk for esc in escalas], pad_ini, pad_fim)
-            ausencias_inteiras = dias_com_ausencia_inteira_do_periodo(c, ini, fim)
-
-            def montar_motor(esc, fatia_ini, _fatia_fim):
-                motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=feriados)
-                exige_memos(motor)
-                motor.celulas_alimentadas = celulas_da_geometria
-                motor.folgas_alimentadas = folgas
-                motor.dias_com_ausencia_inteira = ausencias_inteiras
-                return motor
-
-            r = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
-                                celulas_da_geometria=celulas_da_geometria).resultado
+            apuracao = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
+                                       celulas_da_geometria=celulas_da_geometria,
+                                       carregar_bordas_da_geometria=True)
         except Exception:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
-            r = None
-        if r is not None:
-            sig.update(_sinais_do_motor(r.periodos))
+            pass
+        else:
+            sig.update(_sinais_do_motor(apuracao.resultado.periodos))
     rep10 = collections.defaultdict(set)
diff --git a/app/ponto/tests/test_esmeril_regua_por_dia.py b/app/ponto/tests/test_esmeril_regua_por_dia.py
index 81b8a4448..e8d8b5cc7 100644
--- a/app/ponto/tests/test_esmeril_regua_por_dia.py
+++ b/app/ponto/tests/test_esmeril_regua_por_dia.py
@@ -35,2 +35,4 @@ class ReguaPorDiaTest(TestCase):
         self.cct = []
+        self.folgas = {}
+        self.enterContext(mock.patch('escala.models.FolgaDia.objects.filter', side_effect=self.consultar_folgas))
 
@@ -60,6 +62,6 @@ class ReguaPorDiaTest(TestCase):
         self.celulas[dia(n)] = SimpleNamespace(data=dia(n), colaborador_id=self.colab.pk, trabalha=True,
-                                               escala_geradora_id=ec.pk, escala_geradora=ec,
+                                               escala_geradora_id=ec.pk if ec is not None else None, escala_geradora=ec,
                                                ausencia_id=None, dna=None, ata=None)
 
-    def retrato(self, fim, **kw):
+    def retrato(self, fim, *, ini=INI, erro_feriados=None, erro_ausencias=None, **kw):
         from escala.alimentacao import vinculo_cobre_a_data
@@ -95,3 +97,2 @@ class ReguaPorDiaTest(TestCase):
             mock.patch('escala.alimentacao.escalas_do_periodo_por_colab', side_effect=carregar_vinculos),
-            mock.patch('escala.alimentacao.folgas_do_periodo', return_value={}),
             mock.patch('escala.models.CelulaDia.objects.filter') as celulas,
@@ -101,5 +102,6 @@ class ReguaPorDiaTest(TestCase):
             mock.patch('ponto.turnos.batidas_apuraveis', side_effect=carregar_batidas),
-            mock.patch('ponto.turnos.dias_com_ausencia_inteira_do_periodo', return_value={}),
+            mock.patch('ponto.turnos.dias_com_ausencia_inteira_do_periodo', return_value={},
+                       side_effect=erro_ausencias),
             mock.patch('ponto.turnos.ausencias_do_periodo', return_value=[]),
-            mock.patch('core.feriados._qs', return_value=[]),
+            mock.patch('core.feriados._qs', return_value=[], side_effect=erro_feriados),
             mock.patch('core.regua_cct.get_motor_cct', side_effect=montar),
@@ -110,3 +112,26 @@ class ReguaPorDiaTest(TestCase):
             colabs.return_value.first.return_value = self.colab
-            return assinaturas_do_colab(self.colab, INI, dia(fim), **kw)
+            colabs.return_value.select_related.return_value.first.return_value = self.colab
+            return assinaturas_do_colab(self.colab, ini, dia(fim), **kw)
+
+    def consultar_folgas(self, *, escala_colaborador=None, escala_colaborador_id__in=(), **filtros):
+        # Simula as linhas e o alcance da consulta, sem decidir se o dia e de trabalho.
+        ids = (escala_colaborador.pk,) if escala_colaborador is not None else escala_colaborador_id__in
+        linhas = [(pk, d) for pk in ids for d in self.folgas.get(pk, ())
+                  if filtros.get('data__gte', date.min) <= d <= filtros.get('data__lte', date.max)
+                  and d > filtros.get('data__gt', date.min)
+                  and d == filtros.get('data', d)
+                  and d.month == filtros.get('data__month', d.month)
+                  and d.year == filtros.get('data__year', d.year)]
+        consulta = mock.Mock()
+        consulta.exists.return_value = bool(linhas)
+        consulta.values_list.return_value = linhas
+
+        def ordenar(campo):
+            ordenadas = sorted((d for _, d in linhas), reverse=campo == '-data')
+            ordenada = mock.Mock()
+            ordenada.values_list.return_value.first.return_value = next(iter(ordenadas), None)
+            return ordenada
+
+        consulta.order_by.side_effect = ordenar
+        return consulta
 
@@ -188,2 +213,57 @@ class ReguaPorDiaTest(TestCase):
 
+    def test_geradora_apenas_no_pad_nao_apura_batidas_da_janela(self):
+        desativado = self.vinculo(tipo(), -2)
+        desativado.ativa = False
+        self.celula(-1, desativado)
+        self.celula(0, None)
+        self.marcar(0, '08:00', '10:00')
+
+        self.retrato(0)
+
+        self.assertEqual([], self.periodos())
+
+    def test_folga_mais_proxima_fora_do_pad_classifica_como_na_folha(self):
+        from escala.models import EscalaColaborador, TipoEscala
+
+        te = TipoEscala(**vars(tipo()))
+        ec = EscalaColaborador(pk=1, colaborador_id=self.colab.pk, tipo_escala=te, data_inicio=dia(0), ativa=True)
+        self.vinculos.append(ec)
+        self.folgas[ec.pk] = [date(2026, 11, 30), date(2026, 12, 29)]
+        self.celula(25, ec)  # 04/12. Os tres dias com batidas estao sem celula.
+        dias = [dia(n) for n in (24, 26, 28)]
+        for n in (24, 26, 28):
+            self.marcar(n, '08:00', '17:30')
+
+        # A folha pergunta ao mesmo vinculo sem alimentar um mapa de folgas.
+        esperado = {d: ec.eh_dia_trabalho(d, celulas={}) for d in dias}
+        self.retrato(28, ini=date(2026, 12, 3))
+
+        apurado = {}
+        for _, resultado in self.apuracoes:
+            apurado.update((resultado.dia_da_jornada[id(p)], True) for p in resultado.periodos)
+            apurado.update((resultado.dia_da_jornada[id(p)], False) for p in resultado.periodos_ft)
+        self.assertEqual(esperado, apurado)
+
+    def test_erros_de_carga_propagam_e_erro_do_motor_so_tira_a1_a6(self):
+        from ponto.motor_calculo_v2 import Motor12x36ComEscala
+
+        ec = self.vinculo(tipo(), 0)
+        self.celula(0, ec)
+        self.celulas[dia(0)].ata = {'orfas': ['06:00', '06:05', '06:10']}
+        for n in (0, 1, 2):
+            self.marcar(n, '08:00', '13:40')
+        for n in (3, 4, 5):
+            self.marcar(n, '08:00', '17:30')
+
+        normal = self.retrato(5)
+        self.assertEqual({'A1', 'A5', 'A6'}, set(normal))
+        with mock.patch.object(Motor12x36ComEscala, 'calcular_mes', side_effect=RuntimeError('motor')) as motor:
+            sem_motor = self.retrato(5)
+        motor.assert_called_once()
+        self.assertEqual({'A5': normal['A5']}, sem_motor)
+
+        for carga in ('feriados', 'ausencias'):
+            with self.subTest(carga=carga), self.assertRaisesRegex(RuntimeError, carga):
+                self.retrato(5, **{f'erro_{carga}': RuntimeError(carga)})
+
     def test_vinculo_unico_mantem_a6_e_os_480_minutos_do_turno_com_pausa(self):
```

## Mutantes

Cada bloco passou em `git apply --check` contra a cópia corrigida. `app/ponto/services/esmeril_espelho.py:184`

**M1** repõe as geradoras do pad na lista de candidatos da apuração. Derruba o caso A. `app/ponto/tests/test_esmeril_regua_por_dia.py:223`

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -187,7 +187,7 @@
     from ponto.services.fechamento import apurar_por_fatia
     from ponto.turnos import batidas_apuraveis, dias_com_ausencia_inteira_do_periodo
 
-    geradoras = {cel.escala_geradora_id for cel in celulas.values() if cel.escala_geradora_id}
+    geradoras = {cel.escala_geradora_id for cel in celulas_da_geometria.values() if cel.escala_geradora_id}
     escalas = sorted(escalas_do_periodo(c.pk, ini, fim, mais=geradoras), key=lambda esc: esc.data_inicio)
     if escalas:
         primeiro_dia_batidas = ini - datetime.timedelta(days=1)
```

**M2** repõe o mapa mensal de folgas no motor. Derruba o caso B. `app/ponto/tests/test_esmeril_regua_por_dia.py:245`

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -182,7 +182,7 @@
         sig['A9'] = a9
     from core.feriados import feriados_do_colab
     from core.regua_cct import get_motor_cct
-    from escala.alimentacao import escalas_do_periodo
+    from escala.alimentacao import escalas_do_periodo, folgas_do_periodo
     from ponto.calculador.nucleo import exige_memos
     from ponto.services.fechamento import apurar_por_fatia
     from ponto.turnos import batidas_apuraveis, dias_com_ausencia_inteira_do_periodo
@@ -196,11 +196,13 @@
             timezone.make_aware(datetime.datetime.combine(pad_fim, datetime.time.max))))
         feriados = feriados_do_colab(c, primeiro_dia_batidas, pad_fim, celulas=celulas_da_geometria)
         ausencias_inteiras = dias_com_ausencia_inteira_do_periodo(c, ini, fim)
+        folgas = folgas_do_periodo([esc.pk for esc in escalas], pad_ini, pad_fim)
 
         def montar_motor(esc, fatia_ini, _fatia_fim):
             motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=feriados)
             exige_memos(motor)
             motor.celulas_alimentadas = celulas_da_geometria
+            motor.folgas_alimentadas = folgas
             motor.dias_com_ausencia_inteira = ausencias_inteiras
             return motor
 
```

**M3** move as cargas de feriados e ausências para dentro do `try`. Derruba os dois subcasos de carga do caso C. `app/ponto/tests/test_esmeril_regua_por_dia.py:266`

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -194,9 +194,6 @@
         bs = list(batidas_apuraveis(
             c, timezone.make_aware(datetime.datetime.combine(primeiro_dia_batidas, datetime.time.min)),
             timezone.make_aware(datetime.datetime.combine(pad_fim, datetime.time.max))))
-        feriados = feriados_do_colab(c, primeiro_dia_batidas, pad_fim, celulas=celulas_da_geometria)
-        ausencias_inteiras = dias_com_ausencia_inteira_do_periodo(c, ini, fim)
-
         def montar_motor(esc, fatia_ini, _fatia_fim):
             motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=feriados)
             exige_memos(motor)
@@ -205,6 +202,8 @@
             return motor
 
         try:
+            feriados = feriados_do_colab(c, primeiro_dia_batidas, pad_fim, celulas=celulas_da_geometria)
+            ausencias_inteiras = dias_com_ausencia_inteira_do_periodo(c, ini, fim)
             apuracao = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
                                        celulas_da_geometria=celulas_da_geometria,
                                        carregar_bordas_da_geometria=True)
```

_3829 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
