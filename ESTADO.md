# ESTADO -- o repo e a sessao agora

_Gerado por `bin/relato.sh` (timer de 5 min). **Sem nome e sem CPF**: passa pela mesma raspagem do
RELATO, com a lista de nomes do banco como autoridade._

**Medido em 18/12/2026 17:57:48.**

| | |
|---|---|
| `HEAD` local | `5f5967071 BACKLOG+RELATO+PROMPTS+CORTES: REMEDE-R1 e ACORDA-FATIA2 encerradas, LIMPEZA-3-ORIGEM sobe` |
| `origin/main` | `719b74cfe BACKLOG+RELATO+PROMPTS: ORDEM-VIVA-0412-1830 (aval FIM-DAS-FERRAMENTAS-0412-1830) -- espinha RAMO2, DIA, RAZAO, E4B, RESOLVER-F1, OS6-BOTAO; congelam DISJUNTOR-B3-TARDIO, ACORDA F2, LEIS-NA-VOLTA, GRADE-FONTE-EM-DADOS` |
| commits a subir (`ahead`) | **1685** |

## Disco (VIGIA-DISCO-V2-2611)

**DISCO: AVISO (>= 75%)** -- `/` em **81%** (251.4G usados, 62.2G livres, /dev/vda2)
- volume do Postgres de prod (`saas_db:/var/lib/postgresql/data`): 81% em /dev/vda2 -- **mesmo dispositivo do `/`**: o disco do cliente e este
- tendencia: desde a medida anterior +0.2G em 3 min; desde ~1 h +2.9G em 61 min
- 5 maiores (medidos ha 36 min, **PARCIAL**: algum `du` falhou): worktrees/copias wt-* 79.2G, codex_ws (copias de leitura) 33.3G, outras copias/pastas em ~ 23.6G, tmp do Code (/tmp/claude-*) 19.1G, ~/.codex (sessoes e estado do Codex) 17.7G; nao atribuido 29.8G
- retencao (ultima passada ha 6 min): df antes 81 (251.1G); codex_ws remove 0 (0.0G); tmp_code 0.0G; codex_ses 2.3G; logs_suite gzip-teto 0 (0.0G); docker prune 0 (0.0G); esteira 6.0G; volumes_orfaos 44; df depois 81 (251.2G)
- limiares: 75% AVISO, 85% PAREI: ! DISCO. Limpeza: `bin/retencao_disco.py`, por produtor.
- fotografia de ha 1 min (`logs/disco/linha.md`, gravada pelo `bin/relato.sh`)

## Suite por impacto

Inteiras por pouso, antes × depois — nao sei (faltam recibos em logs/suites.log).

## Raias

- **diff-ramo2-c2t-085210** (`(detached)`) -- **SEM AGENTE**
  - 23 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **513.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/diff-ramo2-c2t-085210.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **diff-ramo2-obra-062726** (`(detached)`) -- **SEM AGENTE**
  - 19 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **515.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/diff-ramo2-obra-062726.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **mut01** (`(detached)`) -- **SEM AGENTE**
  - 39 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **39.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/mut01.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **red_exp_c7_base** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **301.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/red_exp_c7_base.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **red_exp_c7_cura** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **296.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/red_exp_c7_cura.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c11-a** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.4 h**
  - sem declaracao em `logs/raias/wt-abono-c11-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c11-b** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.4 h**
  - sem declaracao em `logs/raias/wt-abono-c11-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1e-mutMa-164100** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1e-mutMa-164100.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1e-mutMb-164135** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1e-mutMb-164135.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1e-mutMc-164208** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1e-mutMc-164208.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1e-mutMd-164243** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1e-mutMd-164243.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1e3-mutMa-170402** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1e3-mutMa-170402.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1e3-mutMb-170437** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1e3-mutMb-170437.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1e3-mutMc-170512** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1e3-mutMc-170512.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1e3-mutMd-170547** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1e3-mutMd-170547.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1e3-mutMe-170622** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1e3-mutMe-170622.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1e3-mutMf-170659** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1e3-mutMf-170659.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1e3-mutMg-170734** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1e3-mutMg-170734.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1e3-mutMh-170807** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1e3-mutMh-170807.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1e3-red-164336** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1e3-red-164336.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1f-mutM1a-182739** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **528.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1f-mutM1a-182739.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1f-mutM1b-182815** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **528.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1f-mutM1b-182815.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1f-mutM2a-182849** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **528.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1f-mutM2a-182849.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1f-mutM2b-182924** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **528.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1f-mutM2b-182924.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1f-mutM3-183001** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **528.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1f-mutM3-183001.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1f-mutM4-183040** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **528.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1f-mutM4-183040.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1f-mutM5-183116** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **528.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1f-mutM5-183116.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1f-mutM6-183152** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **528.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1f-mutM6-183152.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1f-red-175609** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **528.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1f-red-175609.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1g-M1b-203001** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **527.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1g-M1b-203001.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1g-M2a-203037** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **527.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1g-M2a-203037.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1g-M2b-203111** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **527.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1g-M2b-203111.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1g-M3-203144** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **527.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1g-M3-203144.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1g-M4-203933** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **527.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1g-M4-203933.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1g-M5-204006** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **527.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1g-M5-204006.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1g-M6-204041** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **527.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1g-M6-204041.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1h-M1b-205603** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **525.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1h-M1b-205603.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-c1h-M1c-212116** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **525.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-c1h-M1c-212116.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-f2-a-1621** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.6 h**
  - sem declaracao em `logs/raias/wt-abono-f2-a-1621.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-f2-b-1621** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **1.6 h**
  - sem declaracao em `logs/raias/wt-abono-f2-b-1621.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-f2-c-1621** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **1.6 h**
  - sem declaracao em `logs/raias/wt-abono-f2-c-1621.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-j10-1610** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.8 h**
  - sem declaracao em `logs/raias/wt-abono-j10-1610.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-p1-1719** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.6 h**
  - sem declaracao em `logs/raias/wt-abono-p1-1719.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-acorda-c10-062313** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **383.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-acorda-c10-062313.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-acorda-c3e-071346** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **346.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-acorda-c3e-071346.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-acorda-ja-221922** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **353.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-acorda-ja-221922.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-acorda-ja3-011925** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **347.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-acorda-ja3-011925.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-acorda-merge-160812** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **337.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-acorda-merge-160812.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-acorda-reduz-2155** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-acorda-reduz-2155.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-acorda-selos-mundo-2055** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-acorda-selos-mundo-2055.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-agente-modelo-154504** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **529.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-agente-modelo-154504.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-app-msg0-c1-170126** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.9 h**
  - sem declaracao em `logs/raias/wt-app-msg0-c1-170126.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-app-msg0-c2-171431** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **0.7 h**
  - sem declaracao em `logs/raias/wt-app-msg0-c2-171431.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-atela-pouso-212839** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **188.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-atela-pouso-212839.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-atela-pouso2-231207** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **186.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-atela-pouso2-231207.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-aval-conferido-no-censo** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **205.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-aval-conferido-no-censo.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-b3solta-0120** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **16.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-b3solta-0120.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-bo-f4d-a-1525** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.2 h**
  - sem declaracao em `logs/raias/wt-bo-f4d-a-1525.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-bo-f4d-b-1525** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 4 arquivo(s) sujo(s), commit a frente ha **0.2 h**
  - sem declaracao em `logs/raias/wt-bo-f4d-b-1525.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-bo-f4d-c-1525** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **0.2 h**
  - sem declaracao em `logs/raias/wt-bo-f4d-c-1525.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-c64-t12** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 8 arquivo(s) sujo(s), commit a frente ha **7.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-c64-t12.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-c7-red10-194117** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **382.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-c7-red10-194117.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ccm-base-103221** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **512.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ccm-base-103221.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ccm-recusa-090424** (`raia/ccm-recusa-090424`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **502.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ccm-recusa-090424.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-censo300-0120** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **16.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-censo300-0120.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-chromium-red5-195310** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **382.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-chromium-red5-195310.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-chromium-sai-c15-003625** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **353.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-chromium-sai-c15-003625.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-clear-noite-091944** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **534.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-clear-noite-091944.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-clear-v4-143522** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **527.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-clear-v4-143522.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cobparc-s3-1100** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **30.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cobparc-s3-1100.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-abono-pouso-144436** (`(detached)`) -- **SEM AGENTE**
  - 14 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **363.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-abono-pouso-144436.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-abono-x-saida-antecipada-184735** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 5 arquivo(s) sujo(s), commit a frente ha **525.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-abono-x-saida-antecipada-184735.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-abono-x-saida-antecipada-204203** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **357.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-abono-x-saida-antecipada-204203.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-acorda-na-porta-uso-004500** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **113.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-acorda-na-porta-uso-004500.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-acorda-na-porta-uso-012000** (`(detached)`) -- **SEM AGENTE**
  - 14 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **112.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-acorda-na-porta-uso-012000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-acorda-na-porta-uso-022102** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **111.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-acorda-na-porta-uso-022102.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-acorda-na-porta-uso-032412** (`(detached)`) -- **SEM AGENTE**
  - 17 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **110.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-acorda-na-porta-uso-032412.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-acorda-na-porta-uso-035018** (`(detached)`) -- **SEM AGENTE**
  - 19 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **110.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-acorda-na-porta-uso-035018.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-acorda-na-porta-uso-043937** (`(detached)`) -- **SEM AGENTE**
  - 20 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **109.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-acorda-na-porta-uso-043937.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-acorda-na-porta-uso-181501** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **47.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-acorda-na-porta-uso-181501.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-acorda-na-porta-uso-181502** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **46.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-acorda-na-porta-uso-181502.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-acorda-na-porta-uso-215046** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **43.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-acorda-na-porta-uso-215046.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-acorda-na-porta-uso-222201** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **43.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-acorda-na-porta-uso-222201.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-api-retidos-rotulo-051539** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **108.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-api-retidos-rotulo-051539.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-api-retidos-rotulo-052958** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **46.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-api-retidos-rotulo-052958.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-api-retidos-rotulo-200202** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-api-retidos-rotulo-200202.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-api-retidos-rotulo-200703** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-api-retidos-rotulo-200703.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-app-mensagens-msg-0-164140** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.9 h**
  - sem declaracao em `logs/raias/wt-codex-app-mensagens-msg-0-164140.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-app-mensagens-msg-0-170126** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.7 h**
  - sem declaracao em `logs/raias/wt-codex-app-mensagens-msg-0-170126.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-atela-pergunta-propria-sem-par-144600** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **289.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-atela-pergunta-propria-sem-par-144600.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-atomicidade-porta-no-main-022953** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **135.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-atomicidade-porta-no-main-022953.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ausencia-efeito-pos-salvar-fila-215558** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **139.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-ausencia-efeito-pos-salvar-fila-215558.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-aviso-abono-em-dia-trabalhado-003300** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **41.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-aviso-abono-em-dia-trabalhado-003300.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-aviso-abono-em-dia-trabalhado-160847** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **1.6 h**
  - sem declaracao em `logs/raias/wt-codex-aviso-abono-em-dia-trabalhado-160847.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-aviso-abono-em-dia-trabalhado-172359** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.4 h**
  - sem declaracao em `logs/raias/wt-codex-aviso-abono-em-dia-trabalhado-172359.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-aviso-abono-em-dia-trabalhado-203458** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-aviso-abono-em-dia-trabalhado-203458.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-aviso-abono-em-dia-trabalhado-213801** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-aviso-abono-em-dia-trabalhado-213801.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-aviso-abono-em-dia-trabalhado-220602** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **43.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-aviso-abono-em-dia-trabalhado-220602.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-aviso-abono-em-dia-trabalhado-232444** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-aviso-abono-em-dia-trabalhado-232444.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-deise-destrava-104311** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **31.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-deise-destrava-104311.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-deise-destrava-105557** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **30.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-deise-destrava-105557.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-deise-destrava-111735** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **30.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-deise-destrava-111735.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-deise-destrava-121150** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **29.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-deise-destrava-121150.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-deise-destrava-135459** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **29.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-deise-destrava-135459.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-deise-destrava-140205** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **27.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-deise-destrava-140205.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-deise-destrava-144417** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **27.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-deise-destrava-144417.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-deise-destrava-154306** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **26.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-deise-destrava-154306.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-deise-destrava-175601** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **23.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-deise-destrava-175601.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-rotulo-terceiro-vocabulario-085938** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **32.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-rotulo-terceiro-vocabulario-085938.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-rotulo-terceiro-vocabulario-102713** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **31.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-rotulo-terceiro-vocabulario-102713.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-rotulo-terceiro-vocabulario-145541** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.5 h**
  - sem declaracao em `logs/raias/wt-codex-bo-rotulo-terceiro-vocabulario-145541.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-rotulo-terceiro-vocabulario-154903** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.0 h**
  - sem declaracao em `logs/raias/wt-codex-bo-rotulo-terceiro-vocabulario-154903.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-rotulo-terceiro-vocabulario-172549** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.2 h**
  - sem declaracao em `logs/raias/wt-codex-bo-rotulo-terceiro-vocabulario-172549.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-card-sem-dia-oferece-formulario-035131** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **133.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-card-sem-dia-oferece-formulario-035131.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-catraca-sem-linha-105812** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **318.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-catraca-sem-linha-105812.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-cobparc-furos-leitor-parcial-090949** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **32.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-cobparc-furos-leitor-parcial-090949.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-cobparc-furos-leitor-parcial-100048** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **31.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-cobparc-furos-leitor-parcial-100048.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-codex-estado-vigia-cai-131433** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **148.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-codex-estado-vigia-cai-131433.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-codex-estado-vigia-cai-133814** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **148.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-codex-estado-vigia-cai-133814.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-091131** (`(detached)`) -- **SEM AGENTE**
  - 20 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **163.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-091131.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-cron-15-prazo-1412-122330** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **149.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-cron-15-prazo-1412-122330.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-cron-nao-cabe-sombra-87-min-094235** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **151.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-cron-nao-cabe-sombra-87-min-094235.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-cron-nao-cabe-sombra-87-min-100047** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **152.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-cron-nao-cabe-sombra-87-min-100047.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-cron-nao-cabe-sombra-87-min-120158** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **317.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-cron-nao-cabe-sombra-87-min-120158.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-cron-nao-cabe-sombra-87-min-144829** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 6 arquivo(s) sujo(s), commit a frente ha **148.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-cron-nao-cabe-sombra-87-min-144829.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-cron-nao-cabe-sombra-87-min-173339** (`recompoe-cron-nao-cabe-sombra-87-min-173307`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **310.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-cron-nao-cabe-sombra-87-min-173339.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-cron-nao-cabe-sombra-87-min-200941** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **308.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-cron-nao-cabe-sombra-87-min-200941.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-cron-nao-cabe-sombra-87-min-221243** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **301.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-cron-nao-cabe-sombra-87-min-221243.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-custo-de-coordenacao-174840** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **456.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-custo-de-coordenacao-174840.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-custo-de-coordenacao-obra-pronta-acorda-084053** (`acorda-c3f-084053`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 46 arquivo(s) sujo(s), commit a frente ha **346.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-custo-de-coordenacao-obra-pronta-acorda-084053.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **311.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-desligado-porta-do-chamado-090726** (`(detached)`) -- **SEM AGENTE**
  - 30 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **463.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-desligado-porta-do-chamado-090726.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-desligado-porta-do-chamado-170518** (`raia/desligado-porta-170518`) -- **SEM AGENTE**
  - 26 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **465.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-desligado-porta-do-chamado-170518.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-desligados-retidos-universo-044647** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **369.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-desligados-retidos-universo-044647.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-035615** (`dia-batida-sq-0917`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **339.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-035615.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-132508** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **312.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-132508.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-142141** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.9 h**
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-142141.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-150948** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.5 h**
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-150948.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-151806** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.6 h**
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-151806.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-151807** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **2.2 h**
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-151807.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-154902** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.9 h**
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-154902.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-155942** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.7 h**
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-155942.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-161445** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.4 h**
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-161445.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-161808** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.5 h**
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-161808.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-165928** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **144.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-165928.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-171635** (`(detached)`) -- **SEM AGENTE**
  - 24 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **144.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-171635.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-183621** (`(detached)`) -- **SEM AGENTE**
  - 28 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **142.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-183621.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-200327** (`raia/dia-a32-200327`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **141.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-200327.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-001500** (`(detached)`) -- **SEM AGENTE**
  - 26 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **113.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-001500.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-025600** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **110.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-025600.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-034802** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **110.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-034802.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-045758** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **131.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-045758.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-073836** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **130.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-073836.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-075040** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **129.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-075040.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-080334** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **129.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-080334.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-081430** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **129.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-081430.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-094500** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **127.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-094500.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-115500** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **125.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-115500.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-130313** (`(detached)`) -- **SEM AGENTE**
  - 19 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **124.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-130313.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-155300** (`(detached)`) -- **SEM AGENTE**
  - 23 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **121.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-155300.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-210200** (`(detached)`) -- **SEM AGENTE**
  - 24 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **116.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-210200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dp-lote-sem-trava-215500** (`(detached)`) -- **SEM AGENTE**
  - 25 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **115.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dp-lote-sem-trava-215500.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-e1-previsao-24h-223128** (`raia/e1-c3-223128`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **523.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-e1-previsao-24h-223128.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-e4b-sca-25-cobranca-indevida-172100** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **311.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-e4b-sca-25-cobranca-indevida-172100.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-e4b-sca-25-cobranca-indevida-193855** (`e4b-c24-193855`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **309.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-e4b-sca-25-cobranca-indevida-193855.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-e4b-sca-25-cobranca-indevida-201950** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **293.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-e4b-sca-25-cobranca-indevida-201950.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-e4c-f5-82-falta-042408** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **357.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-e4c-f5-82-falta-042408.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-e4c-f8-fila-pos-pouso-020556** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **303.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-e4c-f8-fila-pos-pouso-020556.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-e4d-contrato-rota-b-174640** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **488.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-e4d-contrato-rota-b-174640.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ec141-jornada-42h-1012-1110-175143** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **23.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-ec141-jornada-42h-1012-1110-175143.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ec141-jornada-42h-1012-1110-191039** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **22.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-ec141-jornada-42h-1012-1110-191039.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-escala-nao-descreve-225526** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **354.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-escala-nao-descreve-225526.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-132816** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **28.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-132816.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-132819** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **28.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-132819.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-134517** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **27.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-134517.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-135800** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **27.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-135800.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-141717** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.2 h**
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-141717.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-144400** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.4 h**
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-144400.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-144731** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **27.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-144731.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-145731** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **26.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-145731.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-151352** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **26.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-151352.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-230600** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-230600.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-233704** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-233704.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-expiracao-da-aberta-copia-antiga-214840** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **296.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-expiracao-da-aberta-copia-antiga-214840.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-fds-ferias-com-batida-porta-101539** (`raia/fds-ferias-c3-101539`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **487.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-fds-ferias-com-batida-porta-101539.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-feriado-botao-cortado-090709** (`raia/feriado-faixa-090709`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **488.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-feriado-botao-cortado-090709.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-fim-de-semana-ja-os-6-do-retrato-c11-191419** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **358.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-fim-de-semana-ja-os-6-do-retrato-c11-191419.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folha-online-defasagem-do-gravado-105309** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 20 arquivo(s) sujo(s), commit a frente ha **31.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folha-online-defasagem-do-gravado-105309.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folha-online-defasagem-do-gravado-113905** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **30.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folha-online-defasagem-do-gravado-113905.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folha-online-defasagem-do-gravado-131012** (`(detached)`) -- **SEM AGENTE**
  - 33 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **148.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folha-online-defasagem-do-gravado-131012.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folha-online-defasagem-do-gravado-131133** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **28.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folha-online-defasagem-do-gravado-131133.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folha-online-defasagem-do-gravado-151858** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **146.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folha-online-defasagem-do-gravado-151858.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folha-online-defasagem-do-gravado-172343** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **24.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folha-online-defasagem-do-gravado-172343.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folha-online-defasagem-do-gravado-180040** (`(detached)`) -- **SEM AGENTE**
  - 20 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **192.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folha-online-defasagem-do-gravado-180040.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folha-online-defasagem-do-gravado-180946** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **143.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folha-online-defasagem-do-gravado-180946.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folha-online-defasagem-do-gravado-210708** (`(detached)`) -- **SEM AGENTE**
  - 20 commit(s) a frente do `main`, 143 arquivo(s) sujo(s), commit a frente ha **192.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folha-online-defasagem-do-gravado-210708.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-grade-fonte-em-dados-184800** (`cura-grade-c26-184800`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **311.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-grade-fonte-em-dados-184800.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-heranca-pouso-123245** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **365.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-heranca-pouso-123245.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-holerite-share-webview-061839** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **131.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-holerite-share-webview-061839.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-abaixo-do-minimo-1112-0912-110801** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **150.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-abaixo-do-minimo-1112-0912-110801.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-abaixo-do-minimo-1112-0912-113843** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **150.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-abaixo-do-minimo-1112-0912-113843.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-abaixo-do-minimo-1112-0912-124327** (`(detached)`) -- **SEM AGENTE**
  - 17 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **148.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-abaixo-do-minimo-1112-0912-124327.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **144.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-abaixo-do-minimo-1112-0912-190000** (`raia/intervalo-c35`) -- **SEM AGENTE**
  - 26 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **142.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-abaixo-do-minimo-1112-0912-190000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-abaixo-do-minimo-1112-0912-201920** (`raia/intervalo-c37-201920`) -- **SEM AGENTE**
  - 28 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **141.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-abaixo-do-minimo-1112-0912-201920.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-000625** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **17.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-000625.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-015736** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **15.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-015736.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-021410** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **15.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-021410.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-031925** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **14.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-031925.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-041915** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **13.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-041915.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-042825** (`(detached)`) -- **SEM AGENTE**
  - 25 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **193.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-042825.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-084956** (`(detached)`) -- **SEM AGENTE**
  - 17 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **8.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-084956.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-092125** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 9 arquivo(s) sujo(s), commit a frente ha **267.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-092125.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-093927** (`(detached)`) -- **SEM AGENTE**
  - 19 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **8.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-093927.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-105123** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-105123.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-111343** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-111343.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-112607** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 5 arquivo(s) sujo(s), commit a frente ha **6.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-112607.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-115656** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 6 arquivo(s) sujo(s), commit a frente ha **6.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-115656.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-122517** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 11 arquivo(s) sujo(s), commit a frente ha **5.6 h**
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-122517.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-130322** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **5.3 h**
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-130322.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-135652** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.6 h**
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-135652.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-145158** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **26.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-145158.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-145925** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **26.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-145925.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-154920** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **25.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-154920.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-165446** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **24.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-165446.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-172441** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **24.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-172441.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-173509** (`(detached)`) -- **SEM AGENTE**
  - 35 commit(s) a frente do `main`, 5 arquivo(s) sujo(s), commit a frente ha **183.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-173509.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-225701** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **18.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-225701.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-inventario-gerador-211854** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **305.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-inventario-gerador-211854.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-inventario-pela-regra-143921** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 4 arquivo(s) sujo(s), commit a frente ha **506.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-inventario-pela-regra-143921.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-inventario-pela-regra-192419** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **370.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-inventario-pela-regra-192419.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-justificativa-admin-fora-da-porta-035932** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **109.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-justificativa-admin-fora-da-porta-035932.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lastro-parte-2-fila-opus-075548** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **33.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lastro-parte-2-fila-opus-075548.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lastro-parte-2-fila-opus-092815** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **32.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lastro-parte-2-fila-opus-092815.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-limpeza-1-1212-0850-091909** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **152.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-limpeza-1-1212-0850-091909.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-limpeza-2-alarme-1212-0850-100047** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **152.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-limpeza-2-alarme-1212-0850-100047.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-limpeza-2-alarme-1212-0850-100048** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 6 arquivo(s) sujo(s), commit a frente ha **152.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-limpeza-2-alarme-1212-0850-100048.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-limpeza-2-alarme-1212-0850-102638** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **151.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-limpeza-2-alarme-1212-0850-102638.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-limpeza-2-alarme-1212-0850-110206** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **151.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-limpeza-2-alarme-1212-0850-110206.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-limpeza-2-alarme-1212-0850-115552** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **149.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-limpeza-2-alarme-1212-0850-115552.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-limpeza-3-disco-1212-1318-161905** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **145.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-limpeza-3-disco-1212-1318-161905.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-limpeza-3-disco-1212-1318-164544** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **145.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-limpeza-3-disco-1212-1318-164544.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lost-update-ausencia-000200** (`(detached)`) -- **SEM AGENTE**
  - 19 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **113.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lost-update-ausencia-000200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lost-update-ausencia-010000** (`(detached)`) -- **SEM AGENTE**
  - 21 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **112.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lost-update-ausencia-010000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lost-update-ausencia-061321** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **131.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lost-update-ausencia-061321.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lost-update-ausencia-070647** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **130.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lost-update-ausencia-070647.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lost-update-ausencia-071742** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **130.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lost-update-ausencia-071742.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lost-update-ausencia-083508** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **128.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lost-update-ausencia-083508.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lost-update-ausencia-104547** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **127.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lost-update-ausencia-104547.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lost-update-ausencia-120800** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **125.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lost-update-ausencia-120800.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lost-update-ausencia-125715** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **119.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lost-update-ausencia-125715.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lost-update-ausencia-200200** (`(detached)`) -- **SEM AGENTE**
  - 14 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **117.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lost-update-ausencia-200200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lost-update-ausencia-225300** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **114.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lost-update-ausencia-225300.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lost-update-ausencia-230400** (`(detached)`) -- **SEM AGENTE**
  - 18 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **114.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lost-update-ausencia-230400.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-221052** (`raia/codex-motor-221052`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **517.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-221052.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-013145** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **16.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-013145.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-021838** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **15.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-021838.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-030320** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **14.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-030320.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-080141** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 4 arquivo(s) sujo(s), commit a frente ha **14.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-080141.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-102148** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **7.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-102148.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-104529** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **7.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-104529.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-105907** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-105907.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-113010** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-113010.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-134436** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.9 h**
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-134436.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-154901** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.9 h**
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-154901.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-171459** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.5 h**
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-171459.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-175510** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.5 h**
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-175510.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-184715** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **22.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-184715.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-195519** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **21.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-195519.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-222652** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **19.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-222652.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-224710** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **19.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-224710.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-le-o-turno-235458** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **18.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-le-o-turno-235458.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-noturno-nao-apurado-191709** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **22.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-noturno-nao-apurado-191709.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-noturno-nao-apurado-193011** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **22.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-noturno-nao-apurado-193011.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-noturno-nao-apurado-202334** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **21.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-noturno-nao-apurado-202334.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-noturno-nao-apurado-220354** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 4 arquivo(s) sujo(s), commit a frente ha **21.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-noturno-nao-apurado-220354.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o10-d-permuta-reciproca-193247** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **46.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o10-d-permuta-reciproca-193247.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o10-d-permuta-reciproca-203017** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **45.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o10-d-permuta-reciproca-203017.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o10-d-permuta-reciproca-213401** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o10-d-permuta-reciproca-213401.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o10-d-permuta-reciproca-222202** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **43.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o10-d-permuta-reciproca-222202.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o10-d-permuta-reciproca-231356** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o10-d-permuta-reciproca-231356.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o30-f3-construir-225036** (`(detached)`) -- **SEM AGENTE**
  - 23 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **522.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o30-f3-construir-225036.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o308-044351** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **133.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o308-044351.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o308-052224** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **132.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o308-052224.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o308-055100** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **131.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o308-055100.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o308-070647** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **130.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o308-070647.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o317-093856** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **8.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o317-093856.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o317-112213** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.0 h**
  - sem declaracao em `logs/raias/wt-codex-o317-112213.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o317-120341** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 16 arquivo(s) sujo(s), commit a frente ha **6.0 h**
  - sem declaracao em `logs/raias/wt-codex-o317-120341.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o317-123156** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 4 arquivo(s) sujo(s), commit a frente ha **5.5 h**
  - sem declaracao em `logs/raias/wt-codex-o317-123156.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o317-131727** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 5 arquivo(s) sujo(s), commit a frente ha **5.2 h**
  - sem declaracao em `logs/raias/wt-codex-o317-131727.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o317-144755** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **26.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o317-144755.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-oraculo-e6-43-defeitos-174316** (`(detached)`) -- **SEM AGENTE**
  - 34 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **169.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-oraculo-e6-43-defeitos-174316.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-oraculo-e6-43-defeitos-190242** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **199.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-oraculo-e6-43-defeitos-190242.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ordem-ponteiro-0312-2200-113122** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **342.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-ordem-ponteiro-0312-2200-113122.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-orfaos-dos-censos-de-host-214001** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-orfaos-dos-censos-de-host-214001.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-orfaos-dos-censos-de-host-214229** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-orfaos-dos-censos-de-host-214229.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-orfaos-dos-censos-de-host-215247** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-orfaos-dos-censos-de-host-215247.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-orfaos-dos-censos-de-host-222203** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **43.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-orfaos-dos-censos-de-host-222203.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-orfaos-dos-censos-de-host-222204** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **43.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-orfaos-dos-censos-de-host-222204.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-orfas-voltou-155301** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.5 h**
  - sem declaracao em `logs/raias/wt-codex-orfas-voltou-155301.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-orfas-voltou-171331** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.6 h**
  - sem declaracao em `logs/raias/wt-codex-orfas-voltou-171331.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-os6-botao-do-dia-172557** (`os6-sobre-main-172557`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **312.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-os6-botao-do-dia-172557.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-os6-botao-do-dia-184800** (`cura-os6-c19-184800`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **311.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-os6-botao-do-dia-184800.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-000700** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **113.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-000700.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-000920** (`(detached)`) -- **SEM AGENTE**
  - 40 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **32.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-000920.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-004000** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **113.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-004000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-004325** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **137.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-004325.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-005500** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **112.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-005500.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-012800** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **112.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-012800.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-012900** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **112.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-012900.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-015000** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **111.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-015000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-015400** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **111.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-015400.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-020700** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **111.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-020700.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-021200** (`(detached)`) -- **SEM AGENTE**
  - 14 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **111.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-021200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-021535** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **111.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-021535.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-022755** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **111.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-022755.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-025926** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **110.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-025926.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-033020** (`(detached)`) -- **SEM AGENTE**
  - 17 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **110.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-033020.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-033343** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **110.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-033343.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-035052** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **133.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-035052.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-040545** (`(detached)`) -- **SEM AGENTE**
  - 18 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **109.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-040545.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-040546** (`(detached)`) -- **SEM AGENTE**
  - 18 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **109.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-040546.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-040615** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **133.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-040615.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-042219** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **133.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-042219.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-043000** (`(detached)`) -- **SEM AGENTE**
  - 19 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **109.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-043000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-051130** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **132.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-051130.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-051213** (`(detached)`) -- **SEM AGENTE**
  - 20 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **108.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-051213.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-051428** (`(detached)`) -- **SEM AGENTE**
  - 21 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **108.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-051428.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-053822** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **131.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-053822.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-060920** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **131.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-060920.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-062311** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **131.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-062311.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-072132** (`(detached)`) -- **SEM AGENTE**
  - 14 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **130.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-072132.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-075322** (`(detached)`) -- **SEM AGENTE**
  - 27 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **154.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-075322.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-083005** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **129.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-083005.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-090501** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **127.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-090501.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-102537** (`(detached)`) -- **SEM AGENTE**
  - 17 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **126.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-102537.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-103544** (`(detached)`) -- **SEM AGENTE**
  - 28 commit(s) a frente do `main`, 8 arquivo(s) sujo(s), commit a frente ha **153.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-103544.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-103545** (`(detached)`) -- **SEM AGENTE**
  - 28 commit(s) a frente do `main`, 15 arquivo(s) sujo(s), commit a frente ha **153.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-103545.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-105523** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **30.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-105523.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-110842** (`(detached)`) -- **SEM AGENTE**
  - 31 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **150.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-110842.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-112544** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **30.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-112544.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-114743** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **30.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-114743.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-115000** (`(detached)`) -- **SEM AGENTE**
  - 18 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **125.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-115000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-121941** (`(detached)`) -- **SEM AGENTE**
  - 31 commit(s) a frente do `main`, 16 arquivo(s) sujo(s), commit a frente ha **150.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-121941.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-121944** (`(detached)`) -- **SEM AGENTE**
  - 31 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **150.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-121944.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-124321** (`(detached)`) -- **SEM AGENTE**
  - 34 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **148.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-124321.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-124324** (`(detached)`) -- **SEM AGENTE**
  - 32 commit(s) a frente do `main`, 9 arquivo(s) sujo(s), commit a frente ha **149.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-124324.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-124700** (`(detached)`) -- **SEM AGENTE**
  - 20 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **123.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-124700.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-151100** (`(detached)`) -- **SEM AGENTE**
  - 21 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **122.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-151100.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-152000** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 21 arquivo(s) sujo(s), commit a frente ha **122.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-152000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-154533** (`(detached)`) -- **SEM AGENTE**
  - 36 commit(s) a frente do `main`, 14 arquivo(s) sujo(s), commit a frente ha **146.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-154533.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-162710** (`(detached)`) -- **SEM AGENTE**
  - 41 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **143.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-162710.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-163401** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 9 arquivo(s) sujo(s), commit a frente ha **122.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-163401.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-163402** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 19 arquivo(s) sujo(s), commit a frente ha **122.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-163402.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-165300** (`(detached)`) -- **SEM AGENTE**
  - 23 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **121.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-165300.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-170224** (`(detached)`) -- **SEM AGENTE**
  - 24 commit(s) a frente do `main`, 5 arquivo(s) sujo(s), commit a frente ha **120.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-170224.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-170225** (`(detached)`) -- **SEM AGENTE**
  - 24 commit(s) a frente do `main`, 14 arquivo(s) sujo(s), commit a frente ha **120.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-170225.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-173965** (`(detached)`) -- **SEM AGENTE**
  - 26 commit(s) a frente do `main`, 4 arquivo(s) sujo(s), commit a frente ha **120.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-173965.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-173966** (`(detached)`) -- **SEM AGENTE**
  - 26 commit(s) a frente do `main`, 4 arquivo(s) sujo(s), commit a frente ha **120.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-173966.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-174522** (`(detached)`) -- **SEM AGENTE**
  - 26 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **120.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-174522.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-180200** (`(detached)`) -- **SEM AGENTE**
  - 28 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **120.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-180200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-181207** (`(detached)`) -- **SEM AGENTE**
  - 26 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-181207.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-184747** (`(detached)`) -- **SEM AGENTE**
  - 29 commit(s) a frente do `main`, 10 arquivo(s) sujo(s), commit a frente ha **119.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-184747.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-191656** (`(detached)`) -- **SEM AGENTE**
  - 44 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **143.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-191656.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-195130** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **190.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-195130.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-195701** (`(detached)`) -- **SEM AGENTE**
  - 27 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-195701.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-195702** (`(detached)`) -- **SEM AGENTE**
  - 27 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-195702.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-195703** (`(detached)`) -- **SEM AGENTE**
  - 27 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-195703.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-204508** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **116.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-204508.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-205301** (`(detached)`) -- **SEM AGENTE**
  - 32 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-205301.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-205302** (`(detached)`) -- **SEM AGENTE**
  - 32 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **45.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-205302.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-205803** (`(detached)`) -- **SEM AGENTE**
  - 32 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-205803.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-212600** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **115.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-212600.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-213146** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 16 arquivo(s) sujo(s), commit a frente ha **179.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-213146.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-215350** (`(detached)`) -- **SEM AGENTE**
  - 48 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **139.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-215350.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-222914** (`raia/par-c1v4-222914`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **271.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-222914.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-224101** (`(detached)`) -- **SEM AGENTE**
  - 35 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **44.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-224101.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-224202** (`(detached)`) -- **SEM AGENTE**
  - 35 commit(s) a frente do `main`, 6 arquivo(s) sujo(s), commit a frente ha **44.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-224202.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-224303** (`(detached)`) -- **SEM AGENTE**
  - 35 commit(s) a frente do `main`, 13 arquivo(s) sujo(s), commit a frente ha **44.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-224303.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-231400** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **114.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-231400.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-par-pelo-turno-234300** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **114.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-par-pelo-turno-234300.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista3-chromium-sai-175520** (`(detached)`) -- **SEM AGENTE**
  - 14 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **360.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista3-chromium-sai-175520.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista3-na-esteira-211100** (`(detached)`) -- **SEM AGENTE**
  - 17 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **382.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista3-na-esteira-211100.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista3-pouso-135714** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **363.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista3-pouso-135714.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista3-pouso-153530** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **362.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista3-pouso-153530.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-previsto-zerado-sem-guarda-042200** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **37.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-previsto-zerado-sem-guarda-042200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-previsto-zerado-sem-guarda-052742** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **35.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-previsto-zerado-sem-guarda-052742.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-previsto-zerado-sem-guarda-072751** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **34.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-previsto-zerado-sem-guarda-072751.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-previsto-zerado-sem-guarda-082400** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **33.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-previsto-zerado-sem-guarda-082400.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-previsto-zerado-sem-guarda-171141** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.1 h**
  - sem declaracao em `logs/raias/wt-codex-previsto-zerado-sem-guarda-171141.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-previsto-zerado-sem-guarda-225748** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **161.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-previsto-zerado-sem-guarda-225748.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-publicador-numa-passada-125101** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **5.0 h**
  - sem declaracao em `logs/raias/wt-codex-publicador-numa-passada-125101.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-raiox-dias-deriva-001916** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **136.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-raiox-dias-deriva-001916.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-raiox-dias-deriva-033939** (`raia/raiox-dias-deriva-033939`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **369.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-raiox-dias-deriva-033939.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ramo2-b-em-turno-que-cruza-084712** (`(detached)`) -- **SEM AGENTE**
  - 31 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **367.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-ramo2-b-em-turno-que-cruza-084712.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ramo2-b-em-turno-que-cruza-111717** (`(detached)`) -- **SEM AGENTE**
  - 23 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **513.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-ramo2-b-em-turno-que-cruza-111717.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ramo2-heranca-vao-000938** (`(detached)`) -- **SEM AGENTE**
  - 21 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **377.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-ramo2-heranca-vao-000938.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ramo2-heranca-vao-184823** (`(detached)`) -- **SEM AGENTE**
  - 33 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **345.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-ramo2-heranca-vao-184823.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-razao-da-sobra-173020** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **312.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-razao-da-sobra-173020.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-razao-da-sobra-183024** (`razao-sobre-main-c36`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **308.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-razao-da-sobra-183024.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-rc1-1-ausencia-sem-comprovante-180600** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **119.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-rc1-1-ausencia-sem-comprovante-180600.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-rc1-1-ausencia-sem-comprovante-183700** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **119.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-rc1-1-ausencia-sem-comprovante-183700.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-rc1-1-ausencia-sem-comprovante-193100** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **118.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-rc1-1-ausencia-sem-comprovante-193100.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-regua-do-periodo-vem-da-escala-de-hoje-121210** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **29.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-121210.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-regua-do-periodo-vem-da-escala-de-hoje-124627** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **28.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-124627.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-regua-do-periodo-vem-da-escala-de-hoje-144146** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **27.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-144146.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-regua-do-periodo-vem-da-escala-de-hoje-162936** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **25.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-162936.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-regua-do-periodo-vem-da-escala-de-hoje-180526** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **23.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-180526.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-resolver-passa-na-frente-091238** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **366.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-resolver-passa-na-frente-091238.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-retrato-cai-no-link-121805** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **149.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-retrato-cai-no-link-121805.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-retrato-cai-no-link-131012** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **148.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-retrato-cai-no-link-131012.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-retrato-cai-no-link-142112** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **147.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-retrato-cai-no-link-142112.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-rota-pista-primeiro-152634** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **362.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-rota-pista-primeiro-152634.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-024201** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **135.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-024201.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-032337** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **134.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-032337.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-043741** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **132.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-043741.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-065110** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **130.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-065110.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-080923** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **129.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-080923.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-091855** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **128.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-091855.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-100159** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **146.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-100159.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-103411** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **127.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-103411.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-113305** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **126.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-113305.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-124000** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **125.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-124000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-132800** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **124.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-132800.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-153134** (`(detached)`) -- **SEM AGENTE**
  - 23 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **146.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-153134.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-165843** (`(detached)`) -- **SEM AGENTE**
  - 24 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **144.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-165843.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-202540** (`raia/saida-c38-202540`) -- **SEM AGENTE**
  - 31 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **141.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-202540.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-saida-noturna-no-dia-certo-213907** (`(detached)`) -- **SEM AGENTE**
  - 38 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **137.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-saida-noturna-no-dia-certo-213907.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selo-alarme-no-bwrap-1212-0058-005908** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **160.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selo-alarme-no-bwrap-1212-0058-005908.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selo-le-o-relato-rotacionado-192420** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **286.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selo-le-o-relato-rotacionado-192420.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selo-le-o-relato-rotacionado-194048** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **285.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selo-le-o-relato-rotacionado-194048.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selo-performance-resposta-no-futuro-041712** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **133.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selo-performance-resposta-no-futuro-041712.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selo-so-quando-muda-1212-0840-093415** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **151.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selo-so-quando-muda-1212-0840-093415.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-021406** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **135.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-021406.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-025851** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **134.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-025851.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-030309** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **134.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-030309.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-033057** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **134.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-033057.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-033727** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **134.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-033727.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-034531** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **134.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-034531.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-035500** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **133.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-035500.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-041712** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **133.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-041712.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-042634** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **133.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-042634.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-044351** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **133.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-044351.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-045759** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **132.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-045759.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-045925** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **132.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-045925.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-051800** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **132.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-051800.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-053741** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **132.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-053741.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-150201** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **122.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-150201.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-150202** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **122.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-150202.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-150203** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **122.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-150203.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-154155** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **26.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-154155.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-155430** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **25.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-155430.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-155800** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **121.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-155800.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-160517** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **25.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-160517.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-161826** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **25.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-161826.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-162500** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **121.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-162500.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-164155** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **25.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-164155.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-164400** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **121.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-164400.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-165757** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **25.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-165757.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-171700** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **120.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-171700.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-de-host-vermelhos-no-main-173000** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **119.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-de-host-vermelhos-no-main-173000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-gravam-na-raiz-100048** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **152.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-gravam-na-raiz-100048.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-gravam-na-raiz-111215** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **152.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-gravam-na-raiz-111215.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-gravam-na-raiz-120232** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **149.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-gravam-na-raiz-120232.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-lentos-censo-300-024337** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **15.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-lentos-censo-300-024337.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-lentos-censo-300-025827** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **14.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-lentos-censo-300-025827.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-lentos-censo-300-035724** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **13.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-lentos-censo-300-035724.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-lentos-censo-300-043335** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **13.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-lentos-censo-300-043335.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-lentos-censo-300-050858** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **12.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-lentos-censo-300-050858.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-lentos-censo-300-053857** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **10.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-lentos-censo-300-053857.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-lentos-censo-300-110438** (`(detached)`) -- **SEM AGENTE**
  - 18 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-lentos-censo-300-110438.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-situacao-leitor-cru-c10-184059** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **359.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-situacao-leitor-cru-c10-184059.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-smoke-chromium-encerra-0-152843** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **290.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-smoke-chromium-encerra-0-152843.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-smoke-prazo-curto-demais-052200** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **132.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-smoke-prazo-curto-demais-052200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-smoke-prazo-curto-demais-055100** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **131.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-smoke-prazo-curto-demais-055100.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-suite-por-impacto-231722** (`(detached)`) -- **SEM AGENTE**
  - 18 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **319.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-suite-por-impacto-231722.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-tolerancia-sem-leitor-044054** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 15 arquivo(s) sujo(s), commit a frente ha **179.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-tolerancia-sem-leitor-044054.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ui-rescisao-191710** (`ui-rescisao-c1y-191710`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **310.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-ui-rescisao-191710.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ui-rescisao-195157** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **308.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-ui-rescisao-195157.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ui-rescisao-221123** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **306.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-ui-rescisao-221123.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ui-setas-classe-142735** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.3 h**
  - sem declaracao em `logs/raias/wt-codex-ui-setas-classe-142735.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ui-setas-classe-161948** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.4 h**
  - sem declaracao em `logs/raias/wt-codex-ui-setas-classe-161948.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-ui-setas-classe-175241** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 4 arquivo(s) sujo(s), commit a frente ha **1.4 h**
  - sem declaracao em `logs/raias/wt-codex-ui-setas-classe-175241.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-vermelho-de-base-0612-2210-155600** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **193.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-vermelho-de-base-0612-2210-155600.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-vermelho-de-base-0612-2210-183357** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **191.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-vermelho-de-base-0612-2210-183357.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-vigia-orfas-no-estado-150308** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **457.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-vigia-orfas-no-estado-150308.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-0412-0350** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **350.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-0412-0350.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-1012-1945** (`(detached)`) -- **SEM AGENTE**
  - 29 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **190.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-1012-1945.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-1420-141822** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **291.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-1420-141822.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-1650-165320** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **289.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-1650-165320.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-a4-j1** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **29.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-a4-j1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-a4-j2** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **27.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-a4-j2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-acorda-custo-0027** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **41.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-acorda-custo-0027.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-atomicidade-alarme-0201** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **158.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-atomicidade-alarme-0201.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-clear-vigia-182704** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **527.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-clear-vigia-182704.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-cobparc-004200** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **113.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-cobparc-004200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-instr-020311** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **135.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-instr-020311.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-instr-084520** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **129.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-instr-084520.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-orfaos-acorda-0832** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **33.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-orfaos-acorda-0832.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-orfaos-acorda-k2** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **32.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-orfaos-acorda-k2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-orfaos-acorda-k3** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **31.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-orfaos-acorda-k3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-os6-grade-182903** (`comboio-os6-grade-182903`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **311.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-os6-grade-182903.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-prod-030733** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **134.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-prod-030733.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-prod3-042125** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **133.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-prod3-042125.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-prod4-071830** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **130.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-prod4-071830.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-saida-042244** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **132.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-saida-042244.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-troca-213900** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **116.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-troca-213900.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio3-os6-grade-193823** (`comboio3-os6-grade-193823`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **309.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio3-os6-grade-193823.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio4-0326** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **158.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio4-0326.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio6-0820** (`comboio6-0820`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **153.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio6-0820.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cron15-prazo-002323** (`raia/cron15-prazo-0412`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **497.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cron15-prazo-002323.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-custo-item4** (`wt-custo-item4`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **200.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-custo-item4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-custo-pouso-122309** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **485.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-custo-pouso-122309.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-desligado-caso-m1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **8.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-desligado-caso-m1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-desligado-pai-c8-071132** (`(detached)`) -- **SEM AGENTE**
  - 20 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **467.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-desligado-pai-c8-071132.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-f1-a-1444** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.9 h**
  - sem declaracao em `logs/raias/wt-dia-f1-a-1444.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-f1-b-1444** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.9 h**
  - sem declaracao em `logs/raias/wt-dia-f1-b-1444.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-f1-ctl-1444** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **1.9 h**
  - sem declaracao em `logs/raias/wt-dia-f1-ctl-1444.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-f1-red-1444** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **3.0 h**
  - sem declaracao em `logs/raias/wt-dia-f1-red-1444.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-f2-relogio-1524** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.5 h**
  - sem declaracao em `logs/raias/wt-dia-f2-relogio-1524.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-sobre-main-165921** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **312.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-sobre-main-165921.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-diff-folha-c91-180638** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **143.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-diff-folha-c91-180638.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-e1a-c2-170336** (`e1a-c2-170336`) -- **SEM AGENTE**
  - 21 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **528.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-e1a-c2-170336.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-e4b-sobre-main-123112** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **317.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-e4b-sobre-main-123112.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-e4c-pouso-015526** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **447.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-e4c-pouso-015526.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-e4c-pouso-220427** (`raia/e4c-pouso-220427`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **523.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-e4c-pouso-220427.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-e4c-pouso12-193348** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **382.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-e4c-pouso12-193348.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-e4c-pouso2-174015** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **480.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-e4c-pouso2-174015.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-e4c-red9-151559** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **435.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-e4c-red9-151559.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ec141-main-1330** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.4 h**
  - sem declaracao em `logs/raias/wt-ec141-main-1330.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-emenda-v3-1212-2015-202207** (`raia/emenda-v3-202207`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **141.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-emenda-v3-1212-2015-202207.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-a4-solo-1536** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **26.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-a4-solo-1536.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-a4-solo-1603** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **25.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-a4-solo-1603.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-acorda-orfaos-0724** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **34.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-acorda-orfaos-0724.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-bodeise-0001** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **17.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-bodeise-0001.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-cobparc-005606** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **41.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-cobparc-005606.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-cobparc-022505** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **39.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-cobparc-022505.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-cobparc-082700** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **33.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-cobparc-082700.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-comboio-0108** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **16.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-comboio-0108.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-comboio-0810** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **9.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-comboio-0810.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-desligado-0956** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **8.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-desligado-0956.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-desligado-1103** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-desligado-1103.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-esmeril-acorda-0506** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **36.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-esmeril-acorda-0506.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-esmeril-f1-1320** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **28.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-esmeril-f1-1320.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-intervalo-c62** (`(detached)`) -- **SEM AGENTE**
  - 18 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **9.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-intervalo-c62.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-o10d-082700** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **33.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-o10d-082700.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-o10d-084231** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **33.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-o10d-084231.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-o10d-121918** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **29.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-o10d-121918.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-o10d-125536** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **29.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-o10d-125536.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-o122-0806** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **9.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-o122-0806.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-o156-1109** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-o156-1109.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-o156-1116** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-o156-1116.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-o317-e2** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **7.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-o317-e2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-o317-f4-1258** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.5 h**
  - sem declaracao em `logs/raias/wt-ensaio-o317-f4-1258.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-petrea-w13-1733** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.4 h**
  - sem declaracao em `logs/raias/wt-ensaio-petrea-w13-1733.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-petrea-w4c-1320** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **28.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-petrea-w4c-1320.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-petrea-w5-1540** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **26.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-petrea-w5-1540.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-petrea-w7-1248** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **5.1 h**
  - sem declaracao em `logs/raias/wt-ensaio-petrea-w7-1248.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-petrea-w8-1356** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.0 h**
  - sem declaracao em `logs/raias/wt-ensaio-petrea-w8-1356.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-recalculo-0033** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **17.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-recalculo-0033.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-selos-censo-0842** (`(detached)`) -- **SEM AGENTE**
  - 17 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **9.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-selos-censo-0842.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-selos-e4-1123** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 10 arquivo(s) sujo(s), commit a frente ha **6.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-selos-e4-1123.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-selos-n6-1656** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **25.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-selos-n6-1656.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-selos-n7-1703** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **24.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-selos-n7-1703.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-selos-n8-1735** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **24.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-selos-n8-1735.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-selos-n9-1815** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **23.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-selos-n9-1815.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-uisetas-0410** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **9.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-uisetas-0410.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-wizard-0031** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **17.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-wizard-0031.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-wizard-0236** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **15.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-wizard-0236.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-enxuto3-inteira-125110** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **341.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-enxuto3-inteira-125110.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-esmeril-red-f1c** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-esmeril-red-f1c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-esmeril-red-f1d** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-esmeril-red-f1d.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-esmeril-s3-004040** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **41.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-esmeril-s3-004040.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-fable-030017** (`fable-na-mao-unica-030017`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **377.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-fable-030017.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-feriado-botao-faixa-145321** (`raia/feriado-botao-faixa-145321`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **483.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-feriado-botao-faixa-145321.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-feriado-pouso-150824** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **482.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-feriado-pouso-150824.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-feriado-pouso-181802** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **455.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-feriado-pouso-181802.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folha-mais-feriado-1012-1946** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **190.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folha-mais-feriado-1012-1946.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folha-online-c93-1110** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **30.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folha-online-c93-1110.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-giro5-035600** (`giro5-035600`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **205.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-giro5-035600.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-grade-sobre-main-171258** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **312.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-grade-sobre-main-171258.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-impacto-he-161823** (`(detached)`) -- **SEM AGENTE**
  - 38 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **145.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-impacto-he-161823.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-inteira-par-he-c18-013417** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **136.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-inteira-par-he-c18-013417.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-inteira-raiox-dias-deriva-020737** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **136.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-inteira-raiox-dias-deriva-020737.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-c72-a-1418** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.6 h**
  - sem declaracao em `logs/raias/wt-intervalo-c72-a-1418.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-c72-b-1418** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.6 h**
  - sem declaracao em `logs/raias/wt-intervalo-c72-b-1418.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-c72-ctl-1418** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.6 h**
  - sem declaracao em `logs/raias/wt-intervalo-c72-ctl-1418.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-c72-red-1418** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.6 h**
  - sem declaracao em `logs/raias/wt-intervalo-c72-red-1418.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-c73-medida-1437** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **3.6 h**
  - sem declaracao em `logs/raias/wt-intervalo-c73-medida-1437.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-diff-c63** (`(detached)`) -- **SEM AGENTE**
  - 17 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **8.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-diff-c63.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-diff-c64** (`(detached)`) -- **SEM AGENTE**
  - 19 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **8.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-diff-c64.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-diff-c69** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **5.6 h**
  - sem declaracao em `logs/raias/wt-intervalo-diff-c69.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-main-1135** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-main-1135.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-main-1219** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.7 h**
  - sem declaracao em `logs/raias/wt-intervalo-main-1219.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-t13b-1125** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-t13b-1125.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-inv-red4-195009** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **382.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-inv-red4-195009.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-julga-b3-182917** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **286.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-julga-b3-182917.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-junta-hj071-j1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **31.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-junta-hj071-j1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-junta-retratada-025250** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **39.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-junta-retratada-025250.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-leis-c2-011925** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **351.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-leis-c2-011925.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-leis-c3-103341** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **342.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-leis-c3-103341.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-leis-c4-115151** (`leis-c4-115151`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **341.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-leis-c4-115151.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-leis-na-volta-000755** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **353.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-leis-na-volta-000755.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-limpeza-2-alarme-1212-0850-214613** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **140.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-limpeza-2-alarme-1212-0850-214613.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-limpeza-2-junta-101939** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **151.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-limpeza-2-junta-101939.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-limpeza-2-opus-c3b-102638** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 4 arquivo(s) sujo(s), commit a frente ha **151.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-limpeza-2-opus-c3b-102638.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-limpeza-3-disco-1212-1318-proposta-164000** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **121.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-limpeza-3-disco-1212-1318-proposta-164000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-lost-update-j2-212800** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **116.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-lost-update-j2-212800.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-medida-folha-base-221814** (`(detached)`) -- **SEM AGENTE**
  - 20 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **178.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-medida-folha-base-221814.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-acorda-1720-170110** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **288.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-acorda-1720-170110.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-acorda-172210** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **288.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-acorda-172210.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-acorda-c2-173329** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **288.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-acorda-c2-173329.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-acorda-c3-183216** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **287.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-acorda-c3-183216.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-acorda-c5-230648** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **282.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-acorda-c5-230648.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-atela-141026** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **291.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-atela-141026.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-beco-144016** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **291.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-beco-144016.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-beco-173858** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **288.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-beco-173858.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-beco-230343** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **282.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-beco-230343.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-beco-expir-2334** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **282.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-beco-expir-2334.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-comboio-fase-expir-231342** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **282.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-comboio-fase-expir-231342.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-e4b-141026** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **291.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-e4b-141026.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-e4b-150714** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **290.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-e4b-150714.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-exp-141026** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **291.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-exp-141026.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-expir-1650-165711** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **288.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-expir-1650-165711.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-expir-190737** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **286.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-expir-190737.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-fase-141122** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **291.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-fase-141122.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-fase-170610** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **288.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-fase-170610.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-fase-190737** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **286.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-fase-190737.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-hzip-141026** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **291.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-hzip-141026.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-regen-155221** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **289.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-regen-155221.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-smoke-172245** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **288.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-smoke-172245.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-merge-smoke-175804** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **287.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-merge-smoke-175804.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-motor-diff-n1d-obra** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.9 h**
  - sem declaracao em `logs/raias/wt-motor-diff-n1d-obra.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-motor-diff-n1e-obra** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.5 h**
  - sem declaracao em `logs/raias/wt-motor-diff-n1e-obra.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-motor-diff-t11-obra** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **7.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-motor-diff-t11-obra.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-motor-n1-mut-a-1402** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **1.9 h**
  - sem declaracao em `logs/raias/wt-motor-n1-mut-a-1402.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-motor-n1-mut-b-1402** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.9 h**
  - sem declaracao em `logs/raias/wt-motor-n1-mut-b-1402.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-motor-n1-n9-1414** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.4 h**
  - sem declaracao em `logs/raias/wt-motor-n1-n9-1414.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-motor-n1-red-141628** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 4 arquivo(s) sujo(s), commit a frente ha **3.7 h**
  - sem declaracao em `logs/raias/wt-motor-n1-red-141628.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-motor-n1e-mut-a-1728** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **0.5 h**
  - sem declaracao em `logs/raias/wt-motor-n1e-mut-a-1728.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-motor-n1e-mut-b-1728** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **0.5 h**
  - sem declaracao em `logs/raias/wt-motor-n1e-mut-b-1728.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-mut-expiracao-c6** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **301.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-mut-expiracao-c6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-mut-smoke-c28-195342** (`(detached)`) -- **SEM AGENTE**
  - 28 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **334.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-mut-smoke-c28-195342.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-mut6-botao-erro-console-134707** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **508.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-mut6-botao-erro-console-134707.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o10d-c15-084217** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **33.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o10d-c15-084217.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o30f3-pouso2-133746** (`raia/o30f3-pouso2-133746`) -- **SEM AGENTE**
  - 24 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **484.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o30f3-pouso2-133746.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o317-main-1226** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.5 h**
  - sem declaracao em `logs/raias/wt-o317-main-1226.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-acorda-na-porta-uso-010500** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **112.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-acorda-na-porta-uso-010500.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-acorda-na-porta-uso-022932** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **111.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-acorda-na-porta-uso-022932.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-acorda-na-porta-uso-033319** (`(detached)`) -- **SEM AGENTE**
  - 18 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **110.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-acorda-na-porta-uso-033319.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-acorda-na-porta-uso-044735** (`(detached)`) -- **SEM AGENTE**
  - 21 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **109.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-acorda-na-porta-uso-044735.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-acorda-na-porta-uso-161500** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **120.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-acorda-na-porta-uso-161500.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-acorda-na-porta-uso-175300** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **118.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-acorda-na-porta-uso-175300.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-acorda-na-porta-uso-201200** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **113.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-acorda-na-porta-uso-201200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-acorda-na-porta-uso-232126** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **41.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-acorda-na-porta-uso-232126.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-b3solta-170746** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.5 h**
  - sem declaracao em `logs/raias/wt-opus-b3solta-170746.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-cron-c17-113653** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **150.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-cron-c17-113653.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-cron-c19-120944** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **149.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-cron-c19-120944.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-cron-c22-131322** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **148.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-cron-c22-131322.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-cron-c23-153211** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **146.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-cron-c23-153211.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-custo-item2-225305** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **41.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-custo-item2-225305.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-dieta-janela-0040** (`dieta-janela-1212-0040`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **160.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-dieta-janela-0040.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-esmeril-selos-001300** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **41.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-esmeril-selos-001300.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-hook-9g-2240** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **162.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-hook-9g-2240.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-hook-stop-9g** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **193.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-hook-stop-9g.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-hook-stop-9g-v4** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 10 arquivo(s) sujo(s), commit a frente ha **171.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-hook-stop-9g-v4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-limpeza-2-c4** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **151.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-limpeza-2-c4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-limpeza-2-c5** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **150.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-limpeza-2-c5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-par-p35-124144** (`(detached)`) -- **SEM AGENTE**
  - 32 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **149.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-par-p35-124144.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-parei-estaciona-c2** (`raia/parei-estaciona-c2`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **191.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-parei-estaciona-c2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-petrea-005133** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **36.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-petrea-005133.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-petrea-selos-1650** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.1 h**
  - sem declaracao em `logs/raias/wt-opus-petrea-selos-1650.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-selos-herdados-0233** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **158.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-selos-herdados-0233.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-selos-host-l8-021522** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **134.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-selos-host-l8-021522.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-selos-host-l8c-041251** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **132.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-selos-host-l8c-041251.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-selos-host-l9-0426** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **135.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-selos-host-l9-0426.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-selos-lentos-0725** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **158.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-selos-lentos-0725.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-selos-lentos-114220** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **125.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-selos-lentos-114220.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-selos-lentos-220503** (`opus/selos-lentos-220503`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **128.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-selos-lentos-220503.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ordem-ponteiro-103341** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **342.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ordem-ponteiro-103341.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfaos-c3-mut-222203** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **43.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfaos-c3-mut-222203.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfaos-p1-2308** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfaos-p1-2308.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfaos-p2-0630** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **35.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfaos-p2-0630.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfaos-p2b-0657** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **35.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfaos-p2b-0657.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfas-f2-a-1630** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.5 h**
  - sem declaracao em `logs/raias/wt-orfas-f2-a-1630.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfas-f2-b-1630** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.5 h**
  - sem declaracao em `logs/raias/wt-orfas-f2-b-1630.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfas-f3-a-1722** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **0.6 h**
  - sem declaracao em `logs/raias/wt-orfas-f3-a-1722.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfas-f3-b-1722** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **0.6 h**
  - sem declaracao em `logs/raias/wt-orfas-f3-b-1722.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-os6-pouso-224537** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **379.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-os6-pouso-224537.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-par-he-c36-165200** (`(detached)`) -- **SEM AGENTE**
  - 29 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **119.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-par-he-c36-165200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-par-main-1103** (`(detached)`) -- **SEM AGENTE**
  - 17 commit(s) a frente do `main`, 97 arquivo(s) sujo(s), commit a frente ha **126.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-par-main-1103.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-par-matriz-2317** (`(detached)`) -- **SEM AGENTE**
  - 36 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **43.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-par-matriz-2317.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-par-mede-he-c32-1555** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **122.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-par-mede-he-c32-1555.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-par-pouso-112430** (`par-pouso-112431`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **534.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-par-pouso-112430.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-par-raia-v6-211400** (`(detached)`) -- **SEM AGENTE**
  - 30 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **116.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-par-raia-v6-211400.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-par-v617-201001** (`(detached)`) -- **SEM AGENTE**
  - 29 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **45.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-par-v617-201001.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-par-v617-201701** (`(detached)`) -- **SEM AGENTE**
  - 31 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **45.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-par-v617-201701.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-par-v618-2112** (`(detached)`) -- **SEM AGENTE**
  - 35 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-par-v618-2112.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pauta09-red-b7-1724** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **24.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pauta09-red-b7-1724.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-petrea-codex-opus-1001** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **151.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-petrea-codex-opus-1001.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-porta-merge-162234** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **529.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-porta-merge-162234.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-ausencia-efeito-223322** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **139.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-ausencia-efeito-223322.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-cobparc-202800** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **117.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-cobparc-202800.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-cron15-1412-132102** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **148.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-cron15-1412-132102.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-dia-201946** (`pouso/dia-a32-201946`) -- **SEM AGENTE**
  - 47 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **141.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-dia-201946.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-emenda-v3-205848** (`raia/pouso-emenda-v3-205848`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **141.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-emenda-v3-205848.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-hook-9g-105027** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **151.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-hook-9g-105027.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-hook-9g-112325** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **150.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-hook-9g-112325.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-hook-9g-175746** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **144.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-hook-9g-175746.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-hook-9g-183926** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **141.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-hook-9g-183926.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-hook-9g-201946** (`pouso/hook-9g-201946`) -- **SEM AGENTE**
  - 46 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **141.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-hook-9g-201946.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-limpeza-1-214440** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **140.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-limpeza-1-214440.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-limpeza3-h2-172800** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **120.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-limpeza3-h2-172800.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-lost-201000** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **117.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-lost-201000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-par-185600** (`pouso/par-he-c8-185600`) -- **SEM AGENTE**
  - 45 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **142.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-par-185600.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-petrea-codex-122721** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **149.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-petrea-codex-122721.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-petrea-codex-132513** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **147.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-petrea-codex-132513.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-previsto-c4-143315** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **147.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-previsto-c4-143315.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-ramo2-193120** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **334.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-ramo2-193120.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-saida-082445** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **129.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-saida-082445.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-saida-210526** (`raia/pouso-saida-210526`) -- **SEM AGENTE**
  - 34 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **140.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-saida-210526.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-pouso-v6-200135** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **525.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-pouso-v6-200135.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-previsto-c12-red-1749** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **0.1 h**
  - sem declaracao em `logs/raias/wt-previsto-c12-red-1749.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-previsto-zerado-c6-0350** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **38.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-previsto-zerado-c6-0350.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-raiz-pouso-181651** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **455.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-raiz-pouso-181651.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ramo2-c2p-mut-060049** (`(detached)`) -- **SEM AGENTE**
  - 18 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **516.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ramo2-c2p-mut-060049.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ramo2-c2t-mut-084458** (`(detached)`) -- **SEM AGENTE**
  - 23 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **513.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ramo2-c2t-mut-084458.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ramo2-merge-010018** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **376.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ramo2-merge-010018.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ramo2-pouso-111910** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **342.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ramo2-pouso-111910.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ramo2b-c1-133041** (`ramo2b-c1-133041`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **529.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ramo2b-c1-133041.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ramo2b-c2f-mut-161814** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **529.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ramo2b-c2f-mut-161814.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-razao-red-c11-123030** (`(detached)`) -- **SEM AGENTE**
  - 30 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **342.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-razao-red-c11-123030.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rc-sem-proxima-092448** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **510.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rc-sem-proxima-092448.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-recorte-acorda-j14-013500** (`(detached)`) -- **SEM AGENTE**
  - 14 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **112.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-recorte-acorda-j14-013500.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-recorte-acorda-j16-023952** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **111.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-recorte-acorda-j16-023952.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-recorte-acorda-j17-035816** (`(detached)`) -- **SEM AGENTE**
  - 19 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **110.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-recorte-acorda-j17-035816.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-recorte-acorda-j18-045838** (`(detached)`) -- **SEM AGENTE**
  - 21 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **109.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-recorte-acorda-j18-045838.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-red-c1z4-uirescisao** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **309.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-red-c1z4-uirescisao.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-red-escala-c4-205013** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **355.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-red-escala-c4-205013.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-red-expiracao-c6** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **302.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-red-expiracao-c6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-red-inventario-c10-120127** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **342.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-red-inventario-c10-120127.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-red-inventario-c11-121605** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **341.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-red-inventario-c11-121605.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-red-inventario-c8-105503** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **343.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-red-inventario-c8-105503.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-red-inventario-c9-112355** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **343.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-red-inventario-c9-112355.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-red-os6-c10-203819** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 18 arquivo(s) sujo(s), commit a frente ha **334.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-red-os6-c10-203819.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-red-smoke-c28-195342** (`(detached)`) -- **SEM AGENTE**
  - 27 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **334.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-red-smoke-c28-195342.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-red-tela-c4-204352** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **358.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-red-tela-c4-204352.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rota-pouso-045429** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **349.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rota-pouso-045429.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-saida-base-c56-1340** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **125.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-saida-base-c56-1340.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-selo-o10d-j17** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **29.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-selo-o10d-j17.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-selos-deploy-1640** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **23.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-selos-deploy-1640.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-selos-inventario-1618** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **25.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-selos-inventario-1618.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-selos-m1-juncao-155000** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **122.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-selos-m1-juncao-155000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-selos-m2-mutantes-161100** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **121.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-selos-m2-mutantes-161100.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-selos-m3-mutantes-163200** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **121.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-selos-m3-mutantes-163200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-selos-m4-mutantes-165500** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **121.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-selos-m4-mutantes-165500.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-selos-n5-base-163259** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **25.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-selos-n5-base-163259.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-setas-s13-a-1635** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.4 h**
  - sem declaracao em `logs/raias/wt-setas-s13-a-1635.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-setas-s13-b-1635** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.4 h**
  - sem declaracao em `logs/raias/wt-setas-s13-b-1635.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-sonda-calendario-041508** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **133.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-sonda-calendario-041508.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-sonda-folha-c90-162335** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **145.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-sonda-folha-c90-162335.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-sql-par-cand-015304** (`(detached)`) -- **SEM AGENTE**
  - 37 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **40.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-sql-par-cand-015304.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-suite-impacto-pouso-143624** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **339.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-suite-impacto-pouso-143624.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-suite-roteia-cand-190111** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **526.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-suite-roteia-cand-190111.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-suite-roteia-merge-163524** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **529.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-suite-roteia-merge-163524.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-tela-pouso-043553** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **349.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-tela-pouso-043553.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-tela-pouso17-151457** (`(detached)`) -- **SEM AGENTE**
  - 17 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **434.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-tela-pouso17-151457.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-tela-recomp-000451** (`tela-recomp-000451`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **329.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-tela-recomp-000451.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ui-rescisao-sobre-main-174201** (`ui-rescisao-sobre-main-174201`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **312.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ui-rescisao-sobre-main-174201.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ui-s12-a-1507** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.8 h**
  - sem declaracao em `logs/raias/wt-ui-s12-a-1507.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ui-s12-b-1507** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.8 h**
  - sem declaracao em `logs/raias/wt-ui-s12-b-1507.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ui-s12-ctl-1507** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.8 h**
  - sem declaracao em `logs/raias/wt-ui-s12-ctl-1507.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ui-s12-red-1507** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.8 h**
  - sem declaracao em `logs/raias/wt-ui-s12-red-1507.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vigia-disco-131538** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **527.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vigia-disco-131538.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vizinhos-petrea-122801** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **149.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vizinhos-petrea-122801.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vizinhos-petrea-140044** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **147.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vizinhos-petrea-140044.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-volta-sem3-0715** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **158.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-volta-sem3-0715.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-w2-porta-na-copia-150018** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **456.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-w2-porta-na-copia-150018.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **16 outras worktrees** com arquivo sujo, ZERO commit a frente do `main` e sem declaracao -- copia, nao raia: red_exp_c9_base_122459, wt-codex-desligado-porta-do-chamado-113710, wt-codex-o317-033955, wt-codex-o317-060257, wt-codex-orfaos-dos-censos-de-host-063000, wt-codex-porta-do-export-sem-beco-005601, wt-codex-selos-lentos-censo-300-073239, wt-codex-ui-setas-classe-042001, wt-desligado-juncao-0955, wt-ensaio-o317-0927, wt-ensaio-petrea-w12-1725, wt-intervalo-540-144257, wt-orfaos-p1-m1-2343, wt-orfaos-p1-m2-2343, wt-sql-par-base-015304, wt-teste-retratada-mut-2305

**sem agente: 779** (raia com commit a frente e sem declaracao, esperado 0) -- **a frente do main ha mais de 6 h: 693** -- uniao medida: 795

> Raia sem agente por mais de um marco pede linha de motivo no RELATO -- lei, `!` ou pista (item 4 do aval).

## Obras interrompidas (L-119)

- **SILENCIO-VENCIDO-VOLTA** -- interrompida por `QUARENTENA-DO-COLAB`, desde **29/10 00:19** (1217.6 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Code; DESTRAVA pouso de QUARENTENA-DO-COLAB; base SILENCIO-VENCIDO-VOLTA@7e8648704 (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11
- **QUARENTENA-DO-COLAB** -- interrompida por `OPUS-REPROVOU`, desde **29/10 00:19** (1217.6 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Claude-desenho; DESTRAVA desenho; base wt-quarentena-svv-151703@c9a2a3846 (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); reapli
- **PADRAO-DE-CIMA** -- interrompida por `PDC-DESENHO`, desde **31/10 22:01** (1147.9 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Claude-desenho; DESTRAVA desenho; base PADRAO-DE-CIMA@7635c1c8a (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); decisao de desen
- **COBPARC-FILA-RELOGIO** -- interrompida por `ESTACIONADA-POR-AVAL`, desde **02/11 10:49** (1111.1 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Code; DESTRAVA nada; base COBPARC-FILA-RELOGIO@ab828ddcf (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); mutantes_v4 + suite + o
- **BUG-ENC-CELULAS-FORMA** -- interrompida por `F2 em 01/11 16:19 falta: via singular, selos, suite e impacto (vaga devolvida a F2); raia wt-e4carga-155931, ref refs/rescaldo/1211/wt-e4carga-155931 @a2cd7981d, arquivos fora S7 em logs/rescaldo/1211/censo.r (RESCALDO-DAS-RAIAS-1211). fila 1 (bug, fura)`, idade **nao medivel** (a celula nao diz `em DD/MM HH:MM`) -- **VOLTOU**: a obra FECHOU
  - falta: via singular, selos, suite e impacto (vaga devolvida a F2); raia wt-e4carga-155931, ref refs/rescaldo/1211/wt-e4carga-155931 @a2cd7981d, arq
- **V3-RETOMA-PERIODOS-DA-CELULA** -- interrompida por `P5-MOTOR`, desde **31/10 22:03** (1147.9 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Ronald; DESTRAVA lei período não guardado na célula; base V3-RETOMA-PERIODOS-DA-CELULA@c71b1038b (lista unica GRADE-MESTRA, RESCALDO-CO
- **V3-RETOMA-FILA** -- interrompida por `POUSO-DA-V3`, desde **31/10 13:01** (1156.9 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Code; DESTRAVA pouso de V3; base V3-RETOMA-FILA@0448d88f1 (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); pouso da V3; raia wt-d
- **CODEX-CONTEXTO-DA-CASA** -- interrompida por `CONSTRUTORES-EM-VOO`, desde **30/10 18:10** (1175.8 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Code; DESTRAVA nada; base CODEX-CONTEXTO-DA-CASA@4435ec647 (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); briefs dos construtor
- **O275** -- interrompida por `FORMA-A-X-FORMA-B`, desde **15/10 19:46** (1534.2 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Ronald; DESTRAVA lei FORMA A x FORMA B; base O275@32c8c259e (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); corte entre FORMA A
- **LASTRO-DEGRAU-2** -- interrompida por `CENSO-DE-LEITORES`, desde **29/10 13:02** (1204.9 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Code; DESTRAVA nada; base LASTRO-DEGRAU-2@de6097212 (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); cura anterior no construtor
- **V3-E1** -- interrompida por `MOTIVO-NAO-SEI`, desde **31/10 00:29** (1169.5 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Ronald; DESTRAVA lei V3-E1 C06/C16/24x48; base V3-E1@2430fcc5b (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); motivo: nao sei (
- **O10-C** -- interrompida por `SOLO-LISTA-DO-ADMIN`, desde **06/11 17:02** (1008.9 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Code; DESTRAVA nada; base O10-C@a40577fba (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); volta 2 com lista do admin e porta de
- **OTIMIZA-1** -- interrompida por `SUITE-POR-IMPACTO`, desde **04/11 22:44** (1051.2 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Code; DESTRAVA pouso de SUITE-POR-IMPACTO; base OTIMIZA-1@2d91d5905 (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); suite, repla

**interrompidas_mais_de_24h: 12** (esperado 0) -- abertas: 12 de 13 registradas; topo da ORDEM VIVA: `ORDEM-VIVA-1712-1320`

> Obra interrompida ha mais de 24 h e divida da L-119: ela volta ao topo assim que o interruptor pousa, sem esperar pedido dele.

## Fio morto (O261)

**fio morto: 133** (esperado 0; `fio_morto_alcance`, universo do alcance 2769 dias) -- de **hoje pra frente** 2 -- **FORA DO ESPERADO** -- fora do alarme ate o passivo zerar (fora do `alarma_em_0` do carimbo)

- universo antigo / regressao: `fio_morto` 176 (esperado 0), `fio_morto_cobrando` 176, e de hoje pra frente 1, que nao conta (o teto e do `cartorio.julgar_celula`, nao deste leitor)
- **FORA DO ESPERADO** (carimbo inteiro): `cadastro_sem_turno` mediu 9 e o carimbo espera 0, `ferias_ausencia_sem_agendamento` mediu 59 e o carimbo espera 0, `ferias_concedidos_maior` mediu 1 e o carimbo espera 0, `ferias_dia_sem_ausencia` mediu 5 e o carimbo espera 0, `fio_morto` mediu 176 e o carimbo espera 0, `fio_morto_alcance` mediu 133 e o carimbo espera 0, `fio_morto_cobrando` mediu 176 e o carimbo espera 0, `fio_morto_com_alvo` mediu 1 e o carimbo espera 0, `materializada_viva` mediu 51 e o carimbo espera 0, `validada_projetada_sem_linha` mediu 15128 e o carimbo espera 0
- medido em **2026-12-18T08:07:42.833614-03:00** (9.8 h), dia julgado **2026-12-18**, banco `saas_hasner`
- a rodada ALARMOU: `fio_morto`, `fio_morto_cobrando`, `fio_morto_com_alvo`

## Resolver dia recusado hoje

**Resolver dia recusado hoje: 1** (2026-12-18) -- por usuario: `845:DIEGOCTB` 1 -- fonte `app/core/recusa_critica.py::resolver_dia_recusado`, linha do `ponto.log`.

**porta do export falhou ou divergiu hoje: 3** (2026-12-18, esperado 0) -- VERMELHO -- fonte `app/core/recusa_critica.py::porta_export_falhou_hoje`, linha do `ponto.log`.

## Codex (limite)

**codex recusado por limite: 0 nas ultimas 24 h** (total 19, ultima 2026-12-10 04:27:05) -- fonte `logs/codex/limite.log`, escrito por `bin/codex_pergunta.sh` (rc LIMITE = 75; o Code segue pelo sonnet). chamadas ao Codex nas ultimas 24 h por papel: leitura 107, censo 16, verificador 107, sonda 4, construtor 126. ultimas 5 chamadas (hora, obra, papel, rc): 2026-12-18 17:51:28 INTERVALO-PRE-ASSINALADO-CONTRATO leitura rc=em curso; 2026-12-18 17:52:49 UI-SETAS-CLASSE construtor rc=em curso; 2026-12-18 17:53:16 AUDITA-REGISTROS leitura rc=em curso; 2026-12-18 17:55:14 MOTOR-LE-O-TURNO leitura rc=em curso; 2026-12-18 17:56:26 MOTOR-LE-O-TURNO construtor rc=em curso. uso semanal do plano `pro`: janela principal 70.0% usado (semanal).

vagas do construtor Codex nas ultimas 24h: **126** abertura(s) (vaga 1: 77, vaga 2: 40, vaga 3: 7, vaga 4: 2); aberta(s) sem fechamento: **2** (trilha sem par, nunca ocupada: quem diz presa e o flock) -- 18/12 17:52 UI-SETAS-CLASSE vaga 1; 18/12 17:56 MOTOR-LE-O-TURNO vaga 2

## Orcamento de contexto

contexto: 11% (claude-opus-5-5, janela 1000000 declarada: skill claude-api, tabela Current Models (cache 2026-10-06); 111989 tokens, gatilho 155994) | desde o clear: 0.0h, 0 marcos | CLEAR atendido 46 x seguiu sem clear 7

## Disjuntores (DISJUNTOR-E-CLEAR-RAPIDO)

disparos 24 h (esperado 0): B1=0, B3=9, B4=0, ANEXO-ENXUTO=0 | negacoes 24 h: 71 (sem linha no RELATO, esperado 0: 0) | verificador final sem obra lida (esperado 0): 7 (historico anterior a cura: 6, obras no RELATO) | B3 liberado 24 h: desenho=6, erro-bobo=0 | contexto principal no ultimo Stop: 111989 tokens (Stop 17:57) | espera PAREI ! CLEAR -> /clear: 4.1 min em 3 | recados CLEAR sem operador 24 h: 4 | cache lido 2026-12-18: 436M tokens (ref 30/10 = 390M) | cota 7d: 44% | pisos: pos-compact 111989 (2026-12-18 17:57:21), pos-clear 64822 (2026-12-18 17:43:25) | gatilho C1: 155994 (piso pos-compact 111989 (2026-12-18 17:57:21), teto 200000) | Codex tokens por chamada hoje: censo 9 chamadas, soma 21.9M, media 2.43M, construtor 86 chamadas, soma 288.5M, media 3.35M, leitura 74 chamadas, soma 222.3M, media 3.00M, sonda 2 chamadas, soma 0.9M, media 0.44M, verificador 80 chamadas, soma 138.0M, media 1.73M | Codex orcamento: usado hoje 27.0 pp x orcamento 15.0 pp/dia (semana 70%, acima (so aviso)) | placar MAIS-CODEX (5): ao Codex 24 h (inicios no wrapper, inclui rc 3/4): leitura 107, censo 16, verificador 107, sonda 4, construtor 126, outro 0 | agentes Claude 24 h por modelo/tipo: opus/general-purpose 5, opus/verificador 24 (motivo de cada desvio: nao lido -- incompleto) | tentativas de construtor sem censo aprovado nas 24 h (esperado 0; tentativa = `ini` construtor do chamadas.log, iniciada no wrapper, nao prova que o Codex rodou; sem CENSO APROVADO do wrapper da mesma obra+pid+hash ate 600 s antes; + Agent que passou o hook com a chave desligada): 0 | tentativas de construtor com censo aprovado nas 24 h (ini casado + Agent APROVADO): 113 | aprovacoes do censo nas 24 h (linhas CENSO APROVADO da trilha; uma linha cobre todos os briefs da abertura; nao e abertura): 162 | aberturas negadas por censo nas 24 h: 20 | horas entre a 1a negativa por censo de uma obra e a aprovacao seguinte do brief dela (uniao dos intervalos NEGOU -> APROVADO, 24 h): 24.0 h (esperando agora: CLAUDE-MD-ENXUTO-3, COLHEITA-NUM-BASH, TELA-DIZ-O-QUE-O-SERVIDOR-DISSE, TIPO-NA-FONTE)

## Leitores com derivacao propria do dia (PROGRAMA-CELULA-E-O-DIA)

**leitores com derivacao propria do dia: 0** (status 0 + valor 0) -- esperado no FIM do programa: **0**; catraca declarada: 0 (so encolhe). Medido no ato por AST em 804 arquivos de producao.

_Medidor `app/core/medida_leitor_do_dia.py`; catraca `core/tests/test_medida_leitor_do_dia.py`. O metodo NAO ve: status por INDIRECAO sem literal na funcao (s = MAPA[x], s = f(x)) -- a tabela/funcao chamada e que tem de cair; derivacao que nao vira palavra (booleanos turno_aberto/futuro, relogio lido no leitor) -- so aparece quando vira palavra; funcao que produz UMA palavra so (default do tipo else 'sem_dados'); template e JS (.html/.js nao entram); vocabulario inventado depois deste instrumento, enquanto nao declarado em VOCABULARIO_PARALELO; VALOR mede so os LEITORES da S3 (lista fechada, heranca do criterio (b)): arquivo novo fora dela nao entra; o detector de VALOR (criterio (b) da S3, inalterado) nao atravessa BoolOp: (getattr(p, 'minutos_x', 0) or 0) / 60 passa (hoje so no MONTADOR, ponto/services/espelho.py:113-114); decisao nova num leitor declarado que REUSA o mesmo numero de literais (troca uma palavra por outra) nao sobe sitios._

## Pareadores e derivacoes de dia fora dos juizes (MOTOR-LE-O-TURNO)

**pareadores fora do juiz do par: 9** -- esperado no FIM: **0**.

| funcao | criterio | linhas |
|---|---|---|
| `escala/utils.py::_alinhar_por_papel` | A1 | 542 |
| `escala/utils.py::_papeis_por_alternancia` | A1 | 509 |
| `ponto/calculador/nucleo.py::minutos_do_oraculo` | A1 | 250 |
| `ponto/management/commands/e6_piso_autopsia.py::Command.handle` | A1 | 94 |
| `ponto/management/commands/vigiar_motor_autoridade.py::Command.handle` | A1 | 85 |
| `ponto/turnos.py::_pares_marcados` | A1 | 795 |
| `ponto/motor_calculo_v2.py::turnos_via_autoridade` | nomeado (porta_parear_turnos) | 551 |
| `ponto/motor_calculo_v2.py::MotorBase._turnos_do_juiz` | nomeado (porta_turnos_de_batidas) | 985 |
| `ponto/motor_calculo_v2.py::MotorBase.calcular_mes` | nomeado (heranca_por_gap) | 2691 |

**derivacoes de dia fora do juiz do turno: 54** -- esperado no FIM: **0**.

| funcao | criterio | linhas |
|---|---|---|
| `chamados/juizes.py::_dia_do_contexto_fraco` | B1 | 174 |
| `chamados/juizes.py::_plantio_na_hora_do_slot` | B1 | 283 |
| `chamados/management/commands/migrar_data_evento_dia_do_turno.py::_fonte_viva` | B1 | 103 |
| `chamados/management/commands/migrar_data_evento_dia_do_turno.py::classificar` | B1 | 159 |
| `chamados/services/desvio_escala.py::medir_desvio` | B1 | 65 |
| `chamados/services/disputa_emissao.py::_orfao_resolvido_cross_meianoite` | B1 | 790,791 |
| `chamados/services/materializacao.py::_dia_do_plantio` | B1 | 660 |
| `chamados/services/materializacao.py::_plantio_preenche_furo_na_data` | B1 | 454,478 |
| `chamados/services/materializacao.py::_recusa_ancora_do_slot` | B1 | 677 |
| `chamados/services/passivo_validado.py::reparar` | B1 | 386 |
| `core/esteira_vigia.py::instante_de_ontem` | B1 | 1108 |
| `escala/management/commands/hub_smoke.py::Command.handle.win_map` | B1 | 95 |
| `escala/utils.py::montar_grade_prevista` | B1 | 843 |
| `escala/utils.py::montar_grade_prevista_periodo_por_turno` | B1 | 1595,1660,1673,1681,1965 |
| `folha/export.py::dias_ferias_com_batida` | B1 | 518 |
| `ponto/calculador/nucleo.py::minutos_do_oraculo` | B1 | 117,141,239 |
| `ponto/janelas.py::competencia_fechada` | B1 | 96 |
| `ponto/management/commands/desvio_o68b.py::Command._autopsia` | B1 | 112,121,136 |
| `ponto/management/commands/detectar_intervalo_ausente.py::furos_intervalo` | B1 | 83 |
| `ponto/management/commands/detectar_par_relampago.py::varrer_pares_embutidos` | B1 | 181 |
| `ponto/management/commands/emitir_furo_retroativo.py::Command.handle` | B1 | 71 |
| `ponto/management/commands/marcar_abandono_provisorio.py::Command.handle` | B1 | 56 |
| `ponto/management/commands/plano_b_no_dinheiro.py::Command.handle._espiao._cm_espiao` | B1 | 88 |
| `ponto/management/commands/reconciliar_fantasmas.py::_parse_pendentes` | B1 | 63 |
| `ponto/management/commands/recusar_ponta_pequena.py::Command.handle` | B1 | 71 |
| `ponto/management/commands/supra_juiz.py::Command.handle` | B1 | 121 |
| `ponto/management/commands/vigia_plantio_overnight.py::batidas_fora_do_turno_da_pergunta` | B1 | 86 |
| `ponto/motor_calculo_v2.py::MotorBase._dia_do_turno_do_par` | B1 | 1054 |
| `ponto/motor_calculo_v2.py::MotorBase._intervalo_descontado_no_dia` | B1 | 1485 |
| `ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade` | B1 | 2306,2346,2371,2451,2453,2463 |
| `ponto/motor_calculo_v2.py::MotorBase._previsto_do_dia` | B1 | 1399 |
| `ponto/motor_calculo_v2.py::MotorBase.calcular_mes` | B1 | 2663,2671,2672 |
| `ponto/motor_calculo_v2.py::_periodos_pelo_marco` | B1 | 626,734,735 |
| `ponto/motor_calculo_v2.py::minutos_noturnos` | B1 | 97,98 |
| `ponto/motor_calculo_v2.py::turnos_via_autoridade` | B1 | 518 |
| `ponto/propositor.py::dia_posicional_completo` | B1 | 364 |
| `ponto/registro_batida.py::_casa_marco_proprio` | B1 | 73 |
| `ponto/services/cartorio.py::_julgar_colab_corpo` | B1 | 1419,1590 |
| `ponto/services/credito_parcial.py::dia_do_periodo` | B1 | 77 |
| `ponto/services/dia_pago.py::_dia_de` | B1 | 132 |
| `ponto/services/esmeril_espelho.py::assinaturas_do_colab` | B1 | 181,188 |
| `ponto/services/espelho.py::autoridade_do_periodo` | B1 | 1086,1086,1105,1105 |
| `ponto/services/fechamento.py::_so_a_data` | B1 | 1958,1958 |
| `ponto/services/fechamento.py::apurar_por_fatia` | B1 | 253,255 |
| `ponto/services/fechamento.py::recalcular_fechamento_mes` | B1 | 892,892,894,894,900,900,920,920 |
| `ponto/services/triagem_batida.py::ramo_regularizar_saida` | B1 | 246,253 |
| `ponto/turnos.py::dia_do_turno_da_batida` | B1 | 3087 |
| `ponto/turnos.py::julgar_evento_da_batida` | B1 | 3268 |
| `relatorios/management/commands/diff_extrato_parcial.py::Command._antes` | B1 | 45,51,58,58,61,67,68 |
| `relatorios/management/commands/diff_extrato_parcial.py::Command.handle` | B1 | 102,102,106,106,140,140 |
| `relatorios/views.py::extrato_parcial` | B1 | 556,556,648 |
| `ponto/motor_calculo_v2.py::turnos_via_autoridade` | nomeado (porta_parear_turnos) | 551 |
| `ponto/motor_calculo_v2.py::MotorBase._turnos_do_juiz` | nomeado (porta_turnos_de_batidas) | 985 |
| `ponto/motor_calculo_v2.py::MotorBase.calcular_mes` | nomeado (heranca_por_gap) | 2691 |

Medido no ato por AST em 804 arquivos de producao.
- a classificar pela regra (fora da catraca) A2_menos_A1: 9 -- `escala/utils.py::montar_grade_prevista_periodo_por_turno`, `ponto/adaptador_motor.py::periodos_de_turnos`, `ponto/calculador/alimentacao.py::pontualidade_por_dia`, `ponto/calculador/alimentacao.py::segmentos_do_motor`, `ponto/calculador/periodo.py::segmentos_do_par`, `ponto/motor_calculo_v2.py::MotorBase._intervalos_na_janela`, `ponto/motor_calculo_v2.py::MotorBase.calcular_mes`, `ponto/motor_calculo_v2.py::_periodos_pelo_marco`, `ponto/motor_calculo_v2.py::minutos_noturnos_dos_intervalos`
- a classificar pela regra (fora da catraca) B2_menos_B1: 126 -- `api/views.py::_espelho_do_mes`, `api/views.py::api_bater_ponto`, `api/views.py::api_escala_v2`, `api/views.py::api_justificativas`, `api/views.py::api_me`, `api/views_core.py::api_bater_ponto`, `api/views_core.py::api_me`, `chamados/detector_anomalias.py::detectar_batida_fora_escala`, `chamados/management/commands/arquivar_competencia_encerrada.py::Command._relatorio`, `chamados/management/commands/arquivar_competencia_encerrada.py::Command.handle`, `chamados/management/commands/arquivar_sem_dia_irrecuperavel.py::Command.handle`, `chamados/management/commands/auditar_invariantes_chamados.py::universo_i6`, `chamados/management/commands/backfill_fio_morto_e4b.py::Command.handle`, `chamados/management/commands/disparar_perguntas_competencia.py::Command.handle`, `chamados/management/commands/materializar_passivo_validado.py::Command.handle`, `chamados/management/commands/medir_passivo_slot_celula.py::Command._medir_ids`, `chamados/management/commands/medir_ramo_slot_celula.py::Command.handle`, `chamados/management/commands/migrar_data_evento_dia_do_turno.py::_saida_esperada_do_turno`, `chamados/management/commands/reparar_passivo_desligamento.py::Command.handle`, `chamados/management/commands/vigiar_fio_morto.py::Command.handle`, `chamados/reconciliador.py::veredito_orfa`, `chamados/services/acoes_chamado.py::acao_aprovar_excecao`, `chamados/services/celula_carimbada.py::por_modulo`, `chamados/services/fabrica_da_celula.py::pauta_cadastro_existente`, `chamados/services/fabrica_da_celula.py::perguntar_pela_celula`, `chamados/services/fabrica_da_celula.py::perguntar_por_eventos`, `chamados/services/fio.py::batida_sem_origem_no_horizonte`, `chamados/services/limbo_folgas.py::sugerir_folga`, `chamados/services/materializacao.py::_achar_batida_origem`, `chamados/services/pergunta_no_app.py::encerradas_pelo_resolver`, `chamados/services/tarefa_do_dia.py::instancias_do_turno`, `chamados/services/verbos.py::coletar_lente`, `chamados/services/verbos.py::placar_aceite`, `chamados/services/verbos.py::placar_aceite._jan_pos_cobranca`, `chamados/services/vigia_fio.py::censo`, `chamados/veredito_lavrado.py::_hoje`, `chamados/veredito_lavrado.py::relogio_virou`, `colaboradores/management/commands/marcar_feriado_do_posto.py::Command.handle`, `colaboradores/models.py::LinhaTransporte.custo_mensal`, `colaboradores/services/calendario.py::contexto_calendario`

_Medidor `app/core/medida_turno_do_par.py`; catraca `core/tests/test_medida_turno_do_par.py`. O metodo NAO ve: Sem tipos/execucao: nomes e atributos podem ser homonimos; nao distingue exibicao, competencia, prazo, pausa e par laboral. Fluxo intrafuncao insensivel a ordem, ramos, sobrescritas e alcance. Nao prova origem interprocedural de argumentos nem se pares vieram do juiz. Chamadas dinamicas, getattr de string (mesmo literal como chamada), getattr calculado e apelidos de import fora do modulo podem escapar. Strings literais de getattr/get/subscrito so propagam marcas lexicais E/S/T. Composicao: so fechamento de chamadas estaticas resolvidas por nome/import; self, metodos de objetos e chamadas por parametros nao sao resolvidos. Destino transitivo nao resolvido/sem registro e ignorado; nao distingue dependencia local ausente de chamada externa. Nao ve HTML/JS, codigo gerado, codigo em strings, corpo de modulo ou lambda; nao percorre pastas excluidas, ocultas nem arquivos test_*.py. A1 so ve range com terceiro argumento literal 2 e zip com duas fatias de passo literal 2. Outros pareadores por estado escapam, salvo portas nomeadas. B1 so ve date() sem argumentos e localdate/data_local com operando marcado lexicalmente; outras regras de meia-noite e herancas escapam, salvo gap nomeado. A2 e B2 sao aproximacoes para classificar, nao prova de derivacao da jornada. A catraca de ocorrencias conta cada no de AST reconhecido por (funcao, padrao). Ocorrencia nova em funcao ja contada sobe a contagem do par. As linhas sao publicadas para auditoria. Portas nomeadas reconhecem chamadas estaticas; gap nomeado reconhece data_jornada = _prev_dj sob if com comparacao de _gap_h. Reescritas dessa forma exigem rever o detector; alias DENTRO do if levanta LookupError nas atribuicoes selecionadas: Assign/AnnAssign/AugAssign/NamedExpr. Fontes Name/Attribute _prev_dj propagam aliases locais ate ponto fixo, sem ordem/ramos/sobrescritas; desempacotamento sem casamento posicional e conservador. O detector nao ve for-target, with-as, setattr, chave de dict literal, Subscript de chave nao constante nem escritor em funcao aninhada. A perda da parcela gap por essas formas e cobrada pela catraca numerica e pela igualdade com CONTAGENS_REGISTRADAS. Renomear a funcao ancora e erro explicito._

## `git log --oneline -5`

```
5f5967071 BACKLOG+RELATO+PROMPTS+CORTES: REMEDE-R1 e ACORDA-FATIA2 encerradas, LIMPEZA-3-ORIGEM sobe
e2d210db6 DIAL-CODEX-4-1812-1510: vagas_codex 2 -> 4 (corte Ronald: volta ao teto medido; substitui o DIAL-CODEX-1712-2006)
4f401acdf Merge FERIADO-BOTAO-FAIXA (93aede124): a faixa do feriado sai da regiao rolavel e fica visivel na celula do mes
93aede124 FERIADO-BOTAO-FAIXA c2: a faixa do feriado sai da regiao rolavel e fica visivel na celula do mes
7d5d92e7d FERIADO-BOTAO-FAIXA c2 (RED): a faixa do feriado tem espaco proprio no mes, com ou sem acao
```

## `git status --short`

```
 M .claude/settings.json
 M app/config/crons_duracao.json
 M app/docs/BACKLOG.md
 M app/docs/CORTES.json
 M app/docs/CORTES.md
 M app/docs/GRADE-MESTRA.json
 M app/docs/GRADE-MESTRA.md
 M app/docs/HANDOFF-SESSAO.md
 M app/docs/PROMPTS.md
 M app/docs/RELATO.md
?? MOTOR-LE-O-TURNO.lock
?? app/docs/cct/
?? docs/RELATO.md
?? esteira.pausada
?? fatias_agendadas/abono-no-ar/esteira.out
?? fatias_agendadas/abono-no-ar/esteira_agendada.out
?? fatias_agendadas/abono-no-ar/fatia.done
?? fatias_agendadas/abono-no-ar/msg_commit.txt
?? fatias_agendadas/b2-no-ar/
?? fatias_agendadas/fechador-no-ar/
?? fatias_agendadas/o135-teto20/esteira.out
?? fatias_agendadas/o135-teto20/msg_commit.txt
?? fatias_agendadas/o221-pouso3/
?? fatias_agendadas/o221-pouso4/
?? fatias_agendadas/o221-pouso5/
?? fatias_agendadas/o223-pousob_msg.txt
?? fatias_agendadas/o44-deploy/
?? lance
?? pn
?? po
?? scratchpad/
?? sombra.lock
```

## PLACAR-ESTRUTURAL (L-099) -- o placar PRINCIPAL

> O estrutural se separa do dado. Escala errada e batida furada sempre vao existir. O sistema tem de ser 100% coerente, deterministico e idempotente com o cadastro que TEM: se aparece errado no espelho, esta errado em todo lugar do sistema; se aparece certo, esta certo em todo lugar.

**placar_estrutural: 3 fechado(s), 4 parcial(is), 0 pendente(s) de 7 · AMARELO (termometro vencido (7 dias ou mais sem medir): R1)**

| | resultado | numero de hoje | meta | prova |
|---|---|---|---|---|
| **BATERIA** | o CERTIFICADO (L-114): codigo de calculo so esta PRONTO quando passa a BATERIA de cenarios pela REGRA, em banco de teste, pelas escalas canonicas (6x1, 12x36 diurno e noturno, personalizado sem intervalo) -- e cada dia de dono ESTRUTURA que o termometro acha vira CENARIO aqui ou linha na lista do admin, nunca fica sem destino | UMA familia tem bateria declarada -- turno/marcos (lavratura + residuo do intervalo) --, REMEDIDA 09/10 23:1x nos DOIS modulos que a `fonte` nomeia: **16 cenarios / 64 testes**. ESTA LINHA DIZIA 15 E 48, E ENVELHECEU EM HORAS, pela mao de quem a escreveu: o 13o cenario do test_bateria_lavratura.py -- `SaidaPosicionalDepoisDaPausaTest`, 16 testes -- nasceu nos commits de 09/10 (`185b9af0` R1 balde P e `5d9ec893` L-115 pouso 1, no ar as 22:1x) e a contagem ficou atras dele. O metodo de remedicao se autoriza REPRODUZINDO o numero antigo: os 12 cenarios nominais abaixo somam 34 testes exatos, e o segundo modulo da 3/14 exatos; o delta inteiro e o cenario novo. `_BaseLavratura` e `_BaseMarcos` nao sao caso (zero `def test_`). ponto/tests/test_bateria_lavratura.py da 13 cenarios / 50 testes (lampada invertida, match x janela, evento x ata certa, ancora do sweep, cruza meia-noite, orfa nas duas pontas, dia sem celula, isento, ausencia sobre folga, tres pares no mesmo dia, celula regenerada, veredito converge em duas passadas) e ponto/tests/test_r1_pausa_de_autoridade_mista.py da 3 cenarios / 14 testes, estes NASCIDOS DO TERMOMETRO: os 4 dias que o censo de impacto nomeou (col438 11/09, col518 05/09, col334 25/08, col107 06/09), cada um com cadastro, batidas, ata e a resposta da REGRA escritos como CASO antes do codigo (L-110), mais o contra-exemplo adversarial e o MINUTO do dia ao lado da geometria do par. As outras **6 de 7** familias NAO tem bateria declarada, e e por isso que isto e PARCIAL e nao FECHADO | BATERIA pela regra (L-114) VERDE, sem allowlist, nas 4 familias que mexem em dinheiro -- turno/marcos, escala, ausencia/ferias, folha/export (batida, celula/precedencia e chamado ficam FORA do parametro) --, 4o parametro do fim do estrutural ao lado de 20/20, ESPELHO-VERDADE e FOLHA-ONLINE (corte BATERIA-4O-PARAMETRO-2611); 0 dia de dono ESTRUTURA novo sem destino | logs/r1/suite_veredito_20261009.txt (os tres vereditos lidos pelo PAR exigido na secao 3 do CLAUDE.md -- `^(OK|FAILED)( |$)` MAIS `^Ran N tests`: Ran 14 / OK no modulo, Ran 3163 / OK (skipped=7) na familia ponto inteira, Ran 7018 / OK (skipped=35) nos vizinhos; a nota no pe do arquivo mostra a linha de PROSA de log que casaria o padrao sozinha) + logs/r1/achado_papel_x.md (os dois defeitos MEDIDOS que a bateria passou a morder, com o selo do comportamento velho INVERTIDO em vez de apagado) + logs/r1/predicao_censo_v2.txt (a predicao escrita ANTES de rodar, cujo PROIBIDO recusa ela mesma como certificacao) |
| **SOMA** | INVARIANTE, nao termometro (correcao 1 de 09/10 09:1x): as PARTES somam o TOTAL -- os tres donos (ESTRUTURA, CADASTRO, BATIDA) fecham o total de divergentes, e isso vale para qualquer dado, limpo ou sujo | fecha nas duas competencias (medicao de 24/11, a MESMA do R1): 10 -> ESTRUTURA 26 + CADASTRO 75 + BATIDA 217 = 318 divergentes; 11 -> 37 + 79 + 275 = 391. O comando imprime a soma dos donos ao lado da soma das classes (e6_oraculo.py, linha SOMA: 318 = classes 318 e 391 = classes 391) e o CSV do MESMO julgamento da o mesmo total por dono (CSV_POR_DONO 318 e 391). As horas por dono estao na tabela do R1; a igualdade de HORAS e de uniao de colabs parte a parte NAO foi conferida nesta medicao (execucao unica, sem a sonda de partes da de 06/11). E a MESMA medicao do R1 respondendo OUTRA pergunta: o R1 pergunta quanto o espelho diverge do oraculo (VALOR, e por isso desceu para TERMOMETRO); esta linha pergunta se as partes somam (INVARIANTE, e por isso fica aqui com meta ZERO) | ZERO discrepancia entre a soma dos donos e o total, medida em PRODUCAO | logs/r1remede/r1_dono_10_e_11_20261124.txt (linhas AUTORIDADE SOMA e CSV_POR_DONO das duas competencias) |
| **R2** | so ESTRUTURA fica na fila 1; CADASTRO e BATIDA vao para a lista do admin pela MESMA fonte do Cadastro x Realidade, e nao se curam por codigo | gap real = 7 colabs (5 de CADASTRO fora da lista + col392 e col529 sem chamado), nao 82: BATIDA JA tem casa -- 103 de 118 na 09 e 67 de 75 na 10 com chamado carimbado NO DIA. Uma leitura do corte continua na mesa dele (a lista cresce uma secao de batida, ou BATIDA fica no chamado) | 0 colaborador de dono CADASTRO ou BATIDA sem destino | logs/e6_cauda2c/r2_lista_do_admin.py + r2b.py, medidos em prod so leitura |
| **R3** | dia de turno ABERTO aparece EM ABERTO dizendo O QUE FALTA e MANTEM o numero rotulado (a soma dos pares fechados), igual em tela, PDF, cartao, app e TXT; o turno EM CURSO de hoje nao recebe a palavra -- quem esta dentro da jornada nao deixou nada em aberto | A PALAVRA ALCANCOU O TURNO ABERTO e os 5 leitores seguem CONCORDANDO (tela x PDF, cartao x TXT, calendario x espelho: todos 0 nas duas competencias; TXT=0 e RETIDOS=0 nos 6 pares empresa x competencia, medido CRUZADO HEAD x curada na mesma sombra). O VEREDITO, no universo `Colaborador.objects.filter(situacao="ativo")` (533 colabs): **0 dia de turno aberto MUDO** nas duas competencias. 09/2026: 244 dia-colab de turno aberto = 238 com a palavra + 6 DECIDIDOS pela folha (palavra propria) + 0 em curso. 10/2026: 193 = 135 com a palavra + 0 decididos + 58 EM CURSO (corte parte 2). O MUDOS=0 NAO MUDA DE UNIVERSO: no universo `FechamentoMensal` (607 e 572 colabs) da 275 = 269 + 6 + 0 na 09 e 194 = 136 + 0 + 58 na 10 -- e o 6 DECIDIDO e o mesmo nos dois. O `em curso` anda com o relogio POR DESENHO (`turno_aberto_de(agora=None)` le `timezone.now()`, ponto/turnos.py:1401): 3 medicoes no mesmo banco e no mesmo universo (ativos) deram 59 as 09:31, 58 as 09:43 e 51 as 09:55 -- e sao turnos abertos NO INSTANTE DO DUMP (ultima batida da sombra 03/10 04:11), nao gente na jornada agora. Encolher em_curso so empurra dia para a classe COM palavra, nunca para MUDO; o que nao anda e o MUDOS=0. `dias_em_aberto` subiu de 296 para 323 na 09 e de 133 para 145 na 10 -- +27 e +12 dias que ganharam a palavra, 0 que a perderam. SEGUE PARCIAL, e a parte que falta tem nome: a O130 -- a palavra dizer QUAL marco falta (hoje e a string fixa `Em aberto`). A O130 POUSOU E ESTA NO AR: construida e medida em 04/10 05:2x na raia `raia-o130` (`97079d6e` e `4c8a50aa`, os 23 modulos vizinhos em `Ran 184 / OK`), entrou no main pelo merge `381af46b` e o compositor esta no disco que as tres cascas leem -- o ultimo deploy a publica-lo e o de `b5700cbb` em 09/10 22:1x (`logs/l115/o206_deploy.out`). ESTA LINHA AFIRMOU O CONTRARIO POR CINCO DIAS: ela nomeava o `!` da `janela_auth` como a trava, e a trava nao prendia mais nada. Quem desmente nao e a prosa, e o git -- e desde 09/10 quem pergunta e o selo de host `bin/tests/test_placar_nao_afirma_fora_do_ar.sh`, que cruza todo hash citado aqui com `merge-base --is-ancestor`. O numero dela, medido na sombra com as funcoes REAIS (09, emp 2/3/4, 863 colabs, 16.161 dia-colab com celula): a frase fala em 2.405 e cala em 13.756, min 11 / mediana 45 / MAX 88, por UM compositor (`ponto/services/dia_decidido.py::frase_do_que_falta`) que os CINCO leitores leem -- antes dela o `templates/ponto/espelho.html` montava a SEGUNDA redacao sozinho, com o CODIGO cru do marco (`S 19:00`), que o PDF e o celular nao tinham. Juiz novo = 0: os marcos vem da GRADE e a palavra de `Batida.TIPO_CHOICES`. MESMO ASSIM O R3 NAO VIRA FECHADO AQUI -- a clausula `com o que falta` e redacao dele, e placar nao carimba a propria meta. As duas partes do corte de 05:3x estao cumpridas e o MUDOS=0 esta medido nos dois universos; o que nao esta e a clausula `com o que falta`, que e da redacao dele e nao sai daqui para carimbar fechado. A 2a PALAVRA POUSOU em `7765ceb2` (03/10 14:2x, lei dele das 12:4x): o dia com minuto na ata e ZERO par pareavel leva `sem turno pareado` com o numero da ata rotulado, no molde do `Em aberto` -- **48 dia-colab, 312,9 h** na frota 09+10 (eu havia publicado 10 e 34,6 h, que era a premissa, nao a medicao), com **cartao, tela e api em 48 de 48** e a **grade em 25 de 48**, porque `turnos_do_colab` responde diferente conforme a JANELA pedida (col736: 9 turnos em 21/08-20/09 contra 26 em 01/09-30/09) -- e essa discordancia de janela e do O65, nao da palavra | os 5 leitores iguais, ZERO dia de turno aberto MUDO -- nenhum dia contado sem palavra nenhuma -- e a palavra NOMEANDO o marco ausente. NAO e "todo turno aberto ganha a palavra": dia que a folha DECIDIU tem palavra propria, mais informativa (corte R3 parte 1, 03/10 05:3x; LEI-AKITA 4) | logs/r3_cross/ -- r3_frota_invariante.txt (o MUDOS=0, com a sonda r3_frota.py ao lado), r3_cross_09_e_10.txt (TXT=0/RETIDOS=0 cruzado + o caso col643), r3_recon_universo_fechamento.txt (o mesmo invariante no outro universo), r3_detalhe_as_duas_classes.txt (os 6 decididos NOMEADOS com a palavra de cada um, e a prova de que o em-curso e do dump), r3_curso_agregado_classe_inteira.txt (os 51 em curso medidos SEM AMOSTRA: data_turno 02/10 nos 51, maior batida 04:11 = o dump), r3_suite_vizinhos.txt. Antes: logs/e6_cauda2c/r4_pares.txt + r1_dono_09_e_10.txt (dia_batida_impar). A PALAVRA: autoridade em relatorios/cartao_pela_celula.py:273::folha_manda (datas_em_aberto), aplicada em ponto/services/espelho.py:308, em relatorios/pdf_espelho.py:563 (+ badge :708), lida pelo app em api/views.py:1391 e mantida FORA do TXT com linha propria em folha/porta_export.py:466 |
| **R4** | uma resposta so, frota, 09 e 10: tela x PDF, cartao x TXT, espelho x DiaPago, fechamento x soma do DiaPago, topo do cartao x soma das linhas, app x tela, e o 7o par: soma das LINHAS do DiaPago x BADGE da tela (BUG-LINHA-X-BADGE) | CINCO pares em ZERO nas DUAS competencias (tela x PDF, cartao x TXT, fechamento x soma do DiaPago, topo x soma das linhas, e calendario x espelho de brinde); o par 6 e ZERO por CONSTRUCAO (selo de AST). O SEXTO, espelho x DiaPago, REMEDIDO em 11/10 02:2x pela funcao do CONTADOR (folha/porta_export.py::medir, uma chamada por empresa ativa, na sombra): **7 na 09** e **0 na 10**. Este campo dizia "1 na 09" e "6 na 10", e as duas pontas se trocam por razoes DIFERENTES. A CAUSA DAS DUAS PONTAS ESTA MEDIDA desde 11/10 03:5x, e NAO e nenhuma das duas hipoteses que este campo nomeava (espelho moveu / universo moveu por codigo): as duas sao FALSAS, e o que mudou O SETIMO PAR nasceu em 13/10 (BUG-LINHA-X-BADGE): a soma das linhas do DiaPago contra o BADGE da tela, por par (noturnas, atraso, trabalhadas+folga SOMADA), medida pela funcao do CONTADOR (folha/porta_export.py::linha_x_badge, chamada por medir) na SOMBRA, 3 empresas x 2 competencias: **ZERO divergentes** nas seis. A 09 leva **72** em linha_x_badge_na_exportada (emp2 64 / emp3 7 / emp4 1) -- competencia PAGA, dona a O269, apply so apos 14/10 18h --, e a 10 da ZERO, que e a parte A (45cf0353) de pe. PROVA: logs/parteB_sombra.out. e DADO. PERNA 1, o gravado NAO se moveu -- os 7 DiaPago estao lavrados em 30/09 16:56-16:58 e, na frota, **0 das 11.475** linhas de DiaPago da 09 foi re-lavrada depois de 03/10 (L-092 cumprida). PERNA 2, o espelho NAO se moveu -- a funcao REAL `dias_fora_do_dia_pago`, os mesmos 4 colabs, a MESMA sombra, em **TRES arvores** (ca2d50d9 de 03/10, 1f3d616f de 08/10 e o HEAD a96169b5) devolve **7** nas tres, com os MESMOS dias e os MESMOS valores; e o contador tem UM commit em toda a historia (0a918855, 29/09), anterior a propria medicao baseline. PERNA 3, o codigo do universo NAO move o universo -- `classificar_export`, perguntado nas DUAS arvores contra a MESMA sombra, responde IDENTICO (221 na 09 = 1+149+59+12, e 19 na 10), e a UNICA diferenca em todo o censo e o MOTIVO de col882 na 10. E ISSO CORRIGE O QUE ESTE CAMPO DIZIA: col882 **nao** saiu do universo na cura de 04/10 -- na arvore VELHA ele ja esta `fora`, por `furo_espelho`; 98924ef0 so deu nome proprio a porta (`cadastro_zero`), o que e exatamente o que aquele commit mediu no proprio corpo ("UMA linha move"). O contador PULA `status != "entra"` (folha/porta_export.py:328-331), entao os dias de col882 nao sumiram: seguem divergentes FORA do portao. LOGO a mudanca de 1 para 7 na 09 e de DADO: fechamento novo e/ou RETENCAO que caiu. Quem retinha e a porta `furo_espelho`, que le `motivos_retencao_celula` -- CELULA, nao contador (folha/export.py:914 prova que turnos_abertos/inconsistencias sao IGNORADOS desde HX-BORDA-CELULA, e por isso col499 ENTRA com 4 turnos abertos e 10 inconsistencias) --, e os fechamentos de col290 (#4623, 30/09 16:57) e col146 (#4927, 28/09 00:46) JA EXISTIAM em 03/10: o que caiu foi a retencao, ata lavrada entre 03/10 e 11/10. A MAGNITUDE do delta segue SEM DONO e nao se afirma aqui: os DOIS arquivos de 03/10 discordam -- r4_pares_20261003.txt (15:34), que e o que produziu o "1 na 09 / 6 na 10" deste campo, diz emp2 147/58/12, e sob ELE o crescimento e **+2 na emp2 e +1 na emp3**, CONSISTENTE com os tres colabs novos (col290 e col499 na emp2, col146 na emp3); r4_pares.txt (00:09) diz emp2 143 na 09 e 15 na 10, irreconciliavel com os 156 do outro na 10. QUAL ata derrubou a retencao de cada um, e qual dos dois arquivos de 03/10 mediu outra pergunta, ficam na FILA -- a sombra so tem o estado de HOJE. O par 4 medido tambem FORA do universo do TXT: 607 fechamentos na 09 e 572 na 10, 100% batendo com tolerancia de 0,02 h. Universo do TXT, PERGUNTADO em 11/10: **221 na 09** (emp1 1, emp2 149, emp3 59, emp4 12) e **19 na 10** -- este campo dizia 214 e 21, de logs/e6_cauda2c/r4_pares.txt (que diz emp2 143), enquanto o r4_pares_20261003.txt do MESMO dia dizia emp2 147: o universo tambem andou e tambem nao tinha dono. Os OUTROS contadores da MESMA chamada: oito em ZERO nas duas competencias, e gravado_discorda_da_propria_grade = 1 na 09 (em 03/10 esse 1 era o col305 da clausula (b); QUEM e hoje nao foi reaberto -- ESMERIL-DO-MARCO). Selo VERDE, `falhas=0`, sem allowlist | ZERO em cada par; o que nao for zero vira item da fila 1, maior primeiro | logs/e6_cauda2c/r4_pares.txt, e o contador em logs/placar_estrutural/r4_contador_previsto_cego_20261004.txt (a funcao REAL medir(), nao sonda paralela; a sonda que a executa esta em logs/sombra/r4_contador_previsto_cego_20261004.py) ao lado da medicao honesta anterior em logs/placar_estrutural/r4_previsto_cego_autoridade_20261004.txt, que ela reproduz colab por colab. QUATRO dos seis pares JA tinham comando (selo_leitores_no_mesmo_numero, tolerancia ZERO e sem allowlist) e o par espelho x DiaPago e a 7a testemunha de folha/porta_export.py. Os dois que faltavam foram construidos: par 4 (ORM puro) e par 6 (api/tests/test_r4_par6_app_le_a_tela.py, AST, zero montagem propria -- VERDE). OS TRES REDs de 02/10 23:55 SEGUEM ABERTOS, e desde 03/10 15:4x tem DONO, NUMERO e FROTA -- cada um pelo juiz do seu NIVEL (o oraculo de dia foi importado, nunca copiado; juiz novo = 0): (a) col935 emp2/09, 1 dia (05/09) -- O RED SEGUE ABERTO, e o que envelheceu foi a MEDICAO de 10/10 22:3x: ela comparava CAMPO com CAMPO -- leu `minutos_realizados` do espelho (666,0) contra o pago do dia (665,9896) e publicou 0,01 min --, e a propria prova dela se denuncia na linha "fonte minutos_realizados". PERGUNTADO AO CONTADOR em 11/10 na sombra, que e quem o R4 mede: **10,97 h x 11,10 h = 0,13 h = 7,8 min**, contra tolerancia de 1,2 min (0,02 h). E a BORDA INVERTE QUEM DISCORDA DA BATIDA: as batidas sao 18:52 E e, no dia seguinte, 00:45 S / 01:45 E / 06:58 S -- soma crua 353 + 313 = 666 min, EXATAMENTE o gravado (11,0998 h = 665,99 min); quem esta 7,73 min ABAIXO da batida crua e o ESPELHO (658,27 min), e POR QUE nao esta medido. A bissecao dos 18 commits desde ca2d50d9 (03/10 00:09) CAI SO PARA ELE -- os dois lados dao o mesmo numero em 03/10 e em 11/10 -- e SEGUE ABERTA, maior, para os SEIS casos NOVOS. No mesmo dia-colab segue o defeito da familia do O48: DiaPago#93555 tem horas_trabalhadas=11,0998 com min_prev=0,0 e min_real=0,0, num dia SEM CelulaDia e FORA do vinculo (EC#1186 e admissao 07/09) -- dono do DIA e CADASTRO, dono da LINHA e ESTRUTURA (L-099). OS SEIS CASOS NOVOS DA 09, com dono ESTRUTURA e na ordem que a `meta` manda (maior primeiro): col290 20/09, espelho 12,00 h x gravado 0,00 -- BORDA DA JANELA, classe NOVA e nao a do O48: 20/09 e o ULTIMO dia da competencia, a entrada e 19:00 e a saida e 21/09 07:00, FORA da janela 21/08-20/09; o espelho atribui o turno inteiro ao dia 20 e o DiaPago#97762 grava 0,0 com min_prev 720 e celula#25538 trabalha=True. E A BORDA TEM DOIS LADOS, medido em 11/10 03:0x: o dia 21/09 -- que e da competencia 10, JA LAVRADA (FechamentoMensal#5339, previsto_em 09/10 06:45, 15 linhas dia/motor) -- NAO TEM NENHUMA linha de DiaPago, entao as 12 h desse turno nao estao gravadas em NENHUMA das duas competencias; e a 10 tambem nao as acusa, porque a entrada (20/09 19:00) cai fora da janela dela e o par compara 0 com 0 (prova r4_par6_col290_destino_na_10_20261011_0304.txt). col146 08 e 14/09, espelho 9,00 e 8,99 h x gravado 14,99 e 14,89 -- PAREAR EM FATIA DE 1 DIA: as batidas do dia sao 06:30 SAIDA e 21:30 ENTRADA e a seguinte e 09/09 06:30 SAIDA, entao o turno real e 21:30->06:30 = 9 h; o gravado pareou a cauda da vespera com a cabeca do dia num turno de 06:30->21:30 = 14,99 h, em dia que a celula diz trabalha=False e o juiz do previsto diz 0 min -- ~11,9 h A MAIS, ja dentro do TXT VIGENTE da emp3. col499 24/08, espelho 4,01 h x gravado 0,00 -- O48 LITERAL: o DiaPago#104031 tem minutos_realizados=241 (que E 4,01 h, certo) e horas_trabalhadas=0,0, dois campos da MESMA linha se contradizendo; mais 26 e 30/08 com 1,8 e 3,0 min, cross-meia-noite com min_real 660 exato (segundos/arredondamento, nada mais afirmado). A 09 esta EXPORTADA (ExportacaoDominio vigentes #27 emp2, #24 emp3, #25 emp4) e e PROIBIDO tocar o gravado dela em PROD (RECALC-09): a diferenca entre o que foi PAGO e o que passa a valer e decisao dele, com os dois numeros, nunca cura por codigo -- e e PROIBIDO mexer na tolerancia para o numero cair (L-099). NENHUM dos sete e curado neste marco. PROVA: logs/placar_estrutural/r4_par6_20261011_0223.txt (a frota pelo contador), r4_par6_os_sete_20261011_0156.txt, r4_par6_dono_dos_novos_20261011_0237.txt (dono por caso), r4_par6_quando_lavrou_20261011_0238.txt (as datas), r4_par6_universo_e_borda_20261011_0244.txt (status de hoje e a batida seguinte), r4_par6_quando_20261011_0331.txt (o gravado nao se moveu: 0 de 11.475), r4_par6_bisect_20261011_0335.txt e _0343.txt (a MESMA funcao em TRES arvores), r4_par6_universo_20261011_0344.txt (classificar_export identico nas duas), e a discriminacao fechada em r4_par6_discriminacao_20261011.txt, r4_dono_col935_20261010_2230.txt, r4_passo2_col935_20261010_2231.txt, e a historia em logs/fila/r4_par6_o_numero_de_10_10_leu_campo_lateral_20261011.txt. (b) col305 emp2/09, minutos_previstos 13.020 (217 h) x grade 0: desligado 24/02 com EC#965 ativa e data_fim=None iniciada 21/07; a lavra e de 28/09 00:45:59 e o registro foi editado 28/09 12:21:34 (LOG#590996, u942) -- o gravado envelheceu 11h36 DEPOIS de nascer certo; fora do TXT por rescisao_modulo_proprio; frota 1/1. (c) col882 emp2/10, **10** dias (eram 6 em 03/10; mais dias decorridos, perguntado em 11/10) e 25 batidas (~66 h) com dia pago 0,0 -- e, desde a cura abaixo, FORA do universo `entra_no_txt`, que e POR QUE o par 6 responde 0 na 10 sem que nenhum dia dele tenha sido curado: unico vinculo EC#1059 terminou 06/09 e NAO cobre a janela, mas as 30 celulas foram geradas 21/09 05:50 pela geradora 1059, regeneradas=0; minutos_previstos=0, horas_trabalhadas=0,00 e classificar_export DIZIA ENTRA (clausula CURADA, abaixo); frota 1 de 19 descobertos, o UNICO com batida -- os outros 18 sao todos situacao=ativo sem demissao (956-967 em bloco contiguo; col644 e col66 nas duas competencias). A CLAUSULA "classificar_export diz ENTRA" ESTA CURADA (04/10): a premissa do `cadastro_zero` em folha/export.py perguntava "existe celula na competencia?" como PROXY de "o cadastro descreve o mes?", e o proxy quebra aqui -- 30 celulas, 15 com trabalha=True e previsto 0 nos 30 dias, porque as celulas sao do vinculo ENCERRADO. A premissa agora e o PREVISTO, lido do juiz declarado escala/utils.py::minutos_previstos_do_dia (juiz novo = 0). DIFF de frota pela FUNCAO REAL (classificar_export na sombra, emp 2/3/4, 09 e 10): UMA linha move -- col882 na 10, entra/None -> fora/cadastro_zero -- e a 09 EXPORTADA fica INTACTA, 0 movem nas tres empresas. O que NAO fecha com isso, e e proposital: os 6 dias de espelho x DiaPago SEGUEM, porque o dono deles e CADASTRO (vinculo nao cobre a janela) e a L-099 proibe curar CADASTRO por codigo; o que muda e que ele para de receber um TXT de ZERO e passa a ter NOME na retencao. Os TRES itens de CODIGO abaixo seguem ABERTOS -- esta cura fecha uma CLAUSULA do RED (c), nao um item: as duas portas (demissao e encerrar vinculo alcancarem celula e fechamento). O TRIPWIRE "ativo com batida e previsto 0" NASCEU em 04/10, e ele e as DUAS coisas que faltavam numa so: contador de frota com esperado 0 (secao 4a, papel LAVRA declarado em config/crons.py, horario em app/docs/CRONS.md) que le testemunha de FORA do gravado -- batida apuravel pelo universo de ponto/turnos.py::batidas_apuraveis e previsto pelo juiz escala/utils.py::minutos_previstos_do_dia, nunca FechamentoMensal.minutos_previstos. escala/services/previsto_cego.py (medir + ultimo_lavrado) + lavrar_previsto_cego (--apply ou nada = dry-run) + C3 na lista Cadastro x Realidade + LEITOR em api/views_mensageria.py::api_mensageria_saude (contadores) -- o molde da casa tem QUATRO pernas, e sem a quarta a chave seria lavrada por cron e lida por ninguem (LEI-AKITA 12). MEDIDO pela FUNCAO REAL em 04/10 08:26: **3 na competencia CORRENTE** (col43 44 batidas/3 vinculos, col882 28/1, col924 46/0 -- os tres sem_vinculo_que_cobre) sobre universo 467 de 518 ativos nao isentos, e **5 na 09** (col43, col391, col924, col942 sem_vinculo_que_cobre + col717 fase_indefinida) sobre universo 480; uniao 6, e col882 e exatamente o 1 que entrava no TXT antes da cura da clausula acima. Os intermitentes ficam FORA por LEI (previsto 0 e o certo neles) e sao CONTADOS no proprio numero -- 7 na corrente, 8 na 09 --, pelo precedente do vigiar_motor_autoridade ("frota ativa nao-intermitente"). O numero NAO e 0 e isso e honesto: o dono dos 6 e CADASTRO, e a L-099 proibe curar CADASTRO por codigo -- eles chegam ao admin pela MESMA fonte do Cadastro x Realidade. A primeira sonda dizia 15 e estava ERRADA duas vezes (media por minutos_previstos_periodo, que nao tem UM leitor em producao, e somava 8 intermitentes), e a propria medir() nasceu dizendo universo 0 com 518 ativos porque o .order_by("timestamp") de batidas_apuraveis entrava no GROUP BY: ausencia de sinal lida como sinal bom, hoje mordida por test_MORDE_o_universo_conta_quem_tem_par. O INSTRUMENTO: gravado_discorda_da_propria_grade NAO compara o gravado com a grade viva -- folha/porta_export.py:88::_gravado_x_grade le grade_do_fechamento(fech), a grade que o PROPRIO gravado carrega, e so acusa quando soma_grade == soma_dias_pagos E escalar != soma_grade: e coerencia INTERNA do FechamentoMensal, pega escalar que envelheceu, nunca grade vazia ou errada. Por isso e mudo no col882 (na competencia ABERTA o ramo nem roda; o par dele compara 0 com 0). Quem viu o col882 foi espelho_x_dia_pago, porque o espelho le BATIDA -- testemunha de FORA do gravado. LIMITE do que se pode datar: EscalaColaborador nao tem NENHUM campo de data, entao mudanca em vinculo so se data por LogAuditoria e a linha editar nao nomeia o campo. CODIGO (fila 1): porta de demissao e porta de encerrar vinculo alcancarem celula e fechamento -- as duas sao dado de VINCULO/ESCALA e esperam o ! (L-009). O tripwire e o contador de testemunha de fora do gravado SAIRAM desta lista em 04/10, nascidos juntos em previsto_cego. DADO: NAO espera ! -- a lei e de 02/10 (PENDENTES_RONALD::folha-zero-vinculo-vencido, respondido, col882 na familia (B) com 64,79 h medidas; caminho (a), so Pauta DP, nenhuma porta nova). O ROTEAMENTO ESTA INERTE, medido: as 7 pautas daquele censo (#922,#923,#924,#926,#927 col882,#928,#929) estao todas com lido_em NULO, feito_em NULO e prazo=None, nenhuma aberta em 36 h, dentro de 759 pautas abertas de 957 -- pauta sem prazo e nao lida e a familia do "silenciar exige prazo + tripwire + item de fila". col305 tem ZERO pautas: nao e (A) sem vinculo nem (B) vinculo vencido, e vinculo ABERTO e ativo iniciado 5 meses APOS a demissao, 1/1 na frota e fora do TXT. PROVA: logs/placar_estrutural/r4_pares_20261003.txt, r4_reds_20261003.txt, r4_quando_20261003.txt, r4_frota_vinculo_20261003.txt, r4_pautas_20261003.txt, r4_cadastro_zero_diff_20261004.txt (o DIFF de frota da cura), e a remedicao de 11/10 em r4_par6_20261011_0223.txt, r4_par6_universo_col882_20261011_0215.txt e r4_par6_linha_ou_zero_20261011_0157.txt. O INSTRUMENTO TEM UMA LINHA DE FILA ABERTA, e ela nao e deste marco: folha/porta_export.py:81 colapsa AUSENCIA e ZERO -- `lin is None` e uma linha zerada chegam ao contador como o MESMO 0,0 --, e e por isso que lavratura PARCIAL (col882: 10 dias com batida apuravel e nenhum DiaPago, contra 6 linhas dia/motor na competencia) passa sem nome: colabs_sem_lavratura pergunta "NENHUMA linha no periodo". A cura e contador PROPRIO (dia com batida apuravel e sem DiaPago de nenhum tipo, esperado 0, dono ESTRUTURA), nunca fallback no comparador (LEI-AKITA 1 e 2). Linha em logs/fila/porta_export_81_ausencia_e_zero_dao_o_mesmo_numero_20261011.txt |
| **R5** | idempotencia e determinismo de frota: rejulgar o cartorio 2x e relavrar/recalcular 2x, e a segunda rodada nao muda nada | A LEI FECHA: 2a rodada = ZERO em celula, chamado, DiaPago e hash do FechamentoMensal (competencia 10, empresas 2/3/4, sombra). O CONTEXTO da 1a rodada e que doi: 9.062 DiaPago NASCERAM, 7 morreram, 83 mudaram, e 82 FECHAMENTOS mudaram -- nao e falta de idempotencia, e ATRASO de lavratura, o mesmo fato do R6. LIMITE: a rodada usa `processar_cartorio --apply` SEM `--forcar`, entao o caminho do --forcar (que rejulga mesmo com impressao igual) NAO esta nesta medicao | diferenca ZERO na 2a rodada em celula, ata, chamado nascido ou morto, DiaPago e hash do FechamentoMensal | logs/r5_idempotencia/r5_2345.txt (+ _completo.txt). E os 13 chamados do --forcar tem DOIS produtores, medidos: 9 em 17:51-17:54 (o --forcar) e 4 em 18:00:1x no batente do */5 (o cron, em pares por colab); os 7 orfao_14h nasceram resolvido com celula=None |
| **R6** | contratos N/20 com o que falta em cada celula e a ordem de fechar; e REATIVIDADE -- zero passo manual depois de corrigir um cadastro | REATIVIDADE: ZERO passo manual no caminho de UM colab, medido na sombra (col221, competencia 10: hash 3a5da35a -> 3a42920e sem comando nenhum). Resta o LOTE. CONTRATOS: a frase do juiz, VERBATIM -- "contratos_estruturais: 19/20 verdes" (20 declaradas). 19/20 em 07/12 10:3x: (chamado, um juiz por pergunta) verde (logs/CADEIA-DO-CONTRATO-20/p4_c3). REMEDIDO 26/11 08:4x pela funcao real na copia do F1 (DIA-DA-BATIDA-JUIZ-UNICO): a celula (turno/marcos, um juiz por pergunta) CAIU de proposito -- a catraca por sitio do ponto/tests/test_contract_no_batida_date.py::REGISTRO tem 102 sitios J (65 funcoes) que derivam o dia da batida fora do juiz ponto/turnos.py::dia_das_batidas; 19/20 em 26/10 21:1x: a celula (chamado, um escritor por entidade) VOLTOU -- trilha_x_banco 210 -> 0 em prod pela porta, causa (reentrada) curada em b4bd51ad; 18/20 em 26/10 18:2x, quando ela CAIU -- a trilha da porta diverge do banco em 207 de 18.744 chamados (vigia trilha_x_banco, causa aberta; prova em logs/placar_estrutural/contratos_20261026_1825.txt); 19/20 em 26/10 de manha pelas funcoes REAIS na celula escala (E4 parte 5; logs/placar_estrutural_contratos_20261026.txt); 18/20 em 25/10 (logs/placar_estrutural/contratos_20261025.txt; ate 25/10 esta linha dizia 15/20 e 17, copia de 08/10, porque o selo prometido abaixo NAO existia -- agora existe: core/tests/test_selo_r6_frase_do_juiz.py) -- o N/20 por `core.contratos_estruturais.linha_do_placar()` e o 17 por `::declaradas()`, que e quem responde ESSE numero (o rascunho creditava os dois a `linha_do_placar()`); prova em logs/placar_estrutural/contratos_20261008.txt. A FRASE E COPIADA DO JUIZ PORQUE DAQUI NAO SE CHAMA O JUIZ, e isso e MEDIDO, nao preferencia: `bin/gerar_estado.py:137` poe so `raiz/bin` no sys.path e carrega ESTE arquivo por caminho, e este arquivo nao importa UM modulo do PROJETO (medido por AST em 10/10: o unico import e `datetime` da stdlib, linha 31 -- esta nota dizia "zero" e o zero era do que IMPORTA para o mecanismo, nao do total) -- um `from core import contratos_estruturais` aqui levanta ModuleNotFoundError, o `except` de `_placar_estrutural` o engole e o placar PRINCIPAL do ESTADO vira "_indisponivel_": as SEIS linhas somem em silencio para publicar uma. QUEM IMPEDE A COPIA DE ENVELHECER E O SELO, nao a boa vontade: ele exige a frase AQUI inteira, entao no dia em que uma celula fechar esta linha fica VERMELHA ate alguem remedir -- o contrario de envelhecer em silencio, que e exatamente o que ela fez entre 05/10 e 08/10, dizendo 14/20 com o juiz em 15/20 desde `b4372615`. QUEM PUBLICA O N/20 E UM SO: `core/placar_tickets.py:213`, no contador `contratos_estruturais` do topo do TICKETS, e ele esteve CERTO todo o tempo -- o que aqui havia era a SEGUNDA VERDADE, a mesma forma do `# 22` em comentario que L-100 matou neste mesmo arquivo. ESTA LINHA DIZIA 13 e ela envelheceu NO ITEM (2) ABAIXO, que previa +2 e entregou +1: a celula **turno/marcos x um juiz por pergunta** FECHOU no marco da CELULA-TURNO-FECHA (05/10), e a de **celula/precedencia** NAO foi com ela -- o que fechou turno foi APAGAR o sitio (L-111, aval dele 05/10 09:0x), e apagar o sitio nao responde o que celula/precedencia ainda pergunta: ela espera a relavratura. Previsao de +2 que vira +1 nao e meia-correcao, e um numero que se remede: quem o disse foi `verdes()`, nao esta nota. ESTA LINHA DIZIA 12, e ela envelheceu NO PROPRIO +1 QUE PREVIU: o item (1) abaixo -- ausencia/ferias x juiz -- FECHOU em `c1a1f7b6` (SITUACAO-VIGIA-E-PORTA, 03/10 ~20:4x), e `PENDENTES["ausencia/ferias"]` agora e **0** na fonte. Nao se descobre isso lendo a nota: descobre-se chamando `verdes()` (LEI-AKITA 8). Faltam **7** atingiveis, nao 8. O RED de ">= 12/22" do CONTRATOS-14 (O35, 25/09) ESTA ALCANCADO, e o placar dizia 8. Faltam **5** atingiveis desde 08/10, nao 6 -- e o numero e `total() - verdes()`, com as cinco nomeadas uma a uma em logs/placar_estrutural/contratos_20261008.txt. O TETO E 20, E AGORA E O DENOMINADOR: (chamado, parametro) e (escala, parametro) sao PROIBIDAS de existir por "familia sem campo editavel nao tem celula", a segunda desde o O124 (03/10), e L-100 (lei dele, 03/10 08:13) mandou o TOTAL DESCONTA-LAS -- 20/20 passa a ser alcancavel e os que faltam sao de verdade. A ordem sai do TAMANHO da allowlist MEDIDA, nao da nota: (1) ausencia/ferias x juiz **FECHADA** (`c1a1f7b6`, 03/10) -- era o `!` de 03/10 14:1x (Colaborador.situacao e LAMPADA; a impressao era _gravar_colab em ponto/views.py), e o pendente da familia foi a 0 pelo vigia dos DOIS sentidos + a porta com selo de idempotencia; (2) turno/marcos x juiz **FECHADA** em 05/10 (CELULA-TURNO-FECHA): `PENDENTES["turno/marcos"]` saiu de 23 sitios para **()**, e o ultimo deles morreu porque a FUNCAO morreu -- `escala/utils.py::minutos_realizados_do_dia` foi APAGADA com lapide, e os 6 testes que a sustentavam com ela, pelo `!` da **L-111** (*"sitio com zero chamador de producao AINDA responde enquanto existir no codigo"*). Quem deu o RED foi o selo da propria casa (`test_MORDE_pendente_curado_sai_da_lista`), e um caso novo passou a medir EXISTENCIA por AST ao lado do que mede CHAMADA; a autoridade da familia e `ponto/turnos.py::realizado_do_dia`. **ESTA NOTA PREVIA +2 E SAIU +1, e o motivo nao e meia-correcao**: as duas celulas tinham o mesmo sitio, mas nao a mesma CONDICAO -- celula/precedencia tem allowlist ZERO desde a BUG-145 e segue `verde=False` DE PROPOSITO, porque allowlist zero e UMA das duas condicoes dela e a outra -- o numero chegar ao GRAVADO -- so se cumpre na relavratura (a impressao do cartorio nao hashea a grade, `ponto/services/cartorio.py:93-106`). Verde ali seria selo falando por efeito que ainda nao houve; (3) folha/export x juiz, PENDENTES_FECHAMENTO = **13**, **8** deles dinheiro (4 tela + 1 cobranca), e eles tem FORMA: nao sao sitios avulsos, sao **4 PERGUNTAS** -- aprovar/trancar 6, o que "fechado" quer dizer 4, qual FechamentoMensal e o de hoje 2, ja foi entregue 1 -- e 7 dos 13 moram em `ponto/views.py`. A QUINTA PERGUNTA MORREU em 04/10 e as DUAS saidas tem motivos DIFERENTES: **K5** (*"qual e a competencia encerrada?"*) foi a **0** com uma cura e uma CORRECAO DE ARQUIVO -- `folha/services/ranking_he.py::competencia_mais_recente` escolhia a competencia por `FechamentoMensal.order_by(-ano,-mes).first()` e caiu com a premissa dela (o recalculo POR EVENTO grava durante a competencia: medido em 04/10, a regra propria devolvia 10/2026 com 572 linhas PARCIAIS contra 09/2026 do juiz, 607 linhas, encerrada em 20/09 -- o copiloto rankeava HE de meia competencia), e `holerite/matriz.py::_limites` SAIU POR ESTAR MAL ARQUIVADO, nao por cura: ele responde "quem pertence ao universo", nao "qual e a encerrada", e a autoridade disso e o DOMINIO, que paga por mes CIVIL -- 16 de 19 admitidos 21-31/08 (que a janela 21-20 excluiria) tem o holerite de 08, contra 1 de 17 demitidos 21-31/07 (que ela incluiria). ESTA LINHA DIZIA 19 e 9, e os dois numeros cairam pelo MESMO ato: a pergunta **K8** (*"que FechamentoMensal e o da competencia de hoje?"*), que era a mais barata das cinco, fechou **4 de 6** na raia-k8 -- os 7 defaults de `ponto/views.py` que caiam em `hoje.month`/`hoje.year` passaram a ler o juiz declarado `janela_atual(hoje, <empresa do ato>)[1]`, e o par `data_turno__month`/`data__month` do painel virou `janela_fechamento(...)` em RANGE. **OS 2 QUE FICAM NAO SAO RESTO DE K8: sao outra classe** -- `_pa(mes, ano, 2)` e ENVELOPE declarado sobre os cortes [2..28], com a janela por empresa resolvida DENTRO do laco, e corte 2 nao e mes civil. E O PLACAR **NAO MOVEU**: segue 13 de 20, porque a celula da familia pede allowlist ZERO e sobram 13 -- migrar leitor derruba o CONTADOR, nao a celula. Censo antes em logs/placar_estrutural/r6_fechamento_19_20261004.txt, depois do K8 em logs/placar_estrutural/k8_fechamento_20261004.txt e depois do K5 em logs/placar_estrutural/k5_fechamento_20261004.txt (os 4 que sairam um a um, com a pergunta e a impressao, por `fora_de_autoridade` chamada nas DUAS versoes); (4) chamado x juiz, PENDENTES_CHAMADO JA e 0 e o que segura sao os **24** (eram 27 em 08/10 e 25 em 10/10; medido em logs/placar_estrutural/numeros_do_r6_20261008.txt) de config.crons::JUIZES_POR_VARREDURA (vigia nao julga). REMEDIDO 10/10 pela mesma AST dava **25**, e desceu a **24** em 13/10 pela cura do O258 -- por CURA, nao por mudanca de agenda. O que segura o 24 que o segura tem NOME. Dos dois destinados ao papel `prazo` pela lei dele de 04/10: o `detectar_par_relampago` passou ao papel `prazo` em 27/10, delega a completude a `par_completo` e hoje lavra o sinal C13 na lista do admin. O `flip_automatico` SAIU em 13/10 (O258) e esta linha dizia que ele "espera `corte Ronald: juiz dia_encerrado nasce`" -- o corte VEIO (CORTES.md:151, 10/10, com o predicado corrigido por ele em 12/10 20:0x), o juiz `ponto.turnos::dia_encerrado` nasceu compondo autoridade que ja existia (`turno_aberto_vivo` + `fim_turno`), `ponto/services/flip_auto.py:285` o CHAMA e o cron passou ao papel `prazo` (`PRAZO_DELEGA_A`, cobrada por AST). O numero nao desce por medicao: desce por corte -- e foi o que aconteceu. Fica 1 derivador paralelo da MESMA pergunta (o ramo do dia SEM vinculo de `ponto/supra_juiz.py::classificar_dia`, que a lei de 25/10 15:1x (a) MANTEM pela data; os ramos com turno leem a juiza desde a CASA-CHAMADO-C1), com contador proprio em `ponto/tests/test_contador_teto_por_data_do_dia.py` (ESPERADO=1); (5) chamado x escritor -- ESTA LINHA DIZIA "122 escritas fora de porta em 49 arquivos, em curso na raia wt-esmeril2" e o numero NAO MORA MAIS EM PROSA: a raia o mudou de casa. O VIVO e o teto EXATO por entidade do gate chamados/tests/test_chokepoint_chamado_gate.py, com ALLOWLIST VAZIA -- quem le soma o teto de la; repetir o numero aqui seria a segunda verdade que a L-100 ja matou nesta familia de arquivo (TESTEMUNHA LE, NAO RECALCULA). O teto SO DESCE, e por isso ele prende mesmo sem esta nota; (6) batida x juiz -- a nota da matriz diz "ninguem comecou, nao ha JUIZES[batida] nem PENDENTES[batida]" e ISSO ENVELHECEU DUAS VEZES: as duas chaves existem, a celula ganhou leitor em 12/10 (ponto/tests/test_contract_juiz_batida.py) e o pendente do dinheiro do PAR saiu em 12/10 20:0x pelo corte JUIZ-CALCULAR-PERIODO-NASCE -- JUIZES[batida] declara DUAS autoridades. O TAMANHO DE PENDENTES_BATIDA NAO MORA MAIS NESTA PROSA (dizia "= 2" e a baixa o desmentiu no mesmo dia): quem le soma o teto de test_o_contador_e_o_tamanho_da_lista, pela mesma lei que ja tirou o numero da familia de cima daqui. Verde ainda nao sai, e a allowlist diz por que: sobrou o pendente do "dia em aberto bloqueia a folha?", que e execucao da E2; (7) escala x juiz: as duas chaves seguem ausentes (nem PENDENTES["escala"] nem JUIZES["escala"] -- a unica das 9 familias sem pergunta declarada), mas **ESTA LINHA DIZIA "o UNICO sem censo" e "esse sim cai na TRAVA JUIZ-NOVO", e as duas coisas envelheceram no mesmo dia**: o censo existe desde 08/10 (logs/placar_estrutural/censo_juiz_batida_escala_20261008.txt, medido pelas funcoes reais) e a TRAVA NAO BARRA a declaracao -- MEDIDO pelo grep do proprio selo (08/10): ela ve **56** autoridades contra **54** da base, e as duas a mais tem frase assinada -- e o MECANISMO, que nao envelhece, e que ela cobra frase por FUNCAO e nao por familia, com o excedente assinado. O numero vive no censo, nao aqui. A Q2 se declara por `escala_vigente`, cuja frase ELE assinou em 03/10 (JUIZES-TRES-ASSINATURAS, CORTES.md:119), e a Q3 por `eh_dia_trabalho`, que JA esta na base -- nenhuma string nova. Ficam de fora, como PENDENTES com motivo, os sitios que respondem por conta propria: `ponto/nucleo.py` responde "quem vige neste dia" em DOIS lugares, por `ativa=True` e por "ultima por data_inicio", ignorando a geradora, com o veredito indo ao campo `TurnoMaterializado.dt_fim_previsto` que o cron das */5 le -- e nao aparece em PENDENTES de familia nenhuma, que e por que ele mandou `ponto/nucleo.py:12` PRIMEIRO. O VERDE da celula nao sai da declaracao: depende do O142 (`escala/utils.py::_esc_vigente_do_dia`, obra ja avalizada). A ESCOLHA DO TETO ESTA FEITA e esta linha nao fala mais em 22: das tres saidas que dormiam no PENDENTES_RONALD como `teto-da-matriz-do-estrutural-e-21` (celula vazia verde / TOTAL desconta a familia sem campo / chamado ganha cadastro), L-100 escolheu a SEGUNDA, e o teto virou DERIVADO -- `total()` le `configuracao_efeito.familias_com_parametro()`, a mesma autoridade que decide se a celula pode existir, entao o dia em que o chamado ganhar cadastro o ponto volta sozinho (O135, 04/10) | N = 20 e zero passo manual (o teto saiu de 22 por L-100, 03/10: desconta familia sem campo editavel; quem o responde e core.contratos_estruturais.total()) | logs/placar_estrutural/numeros_do_r6_20261010.txt (o item (4) REMEDIDO em 10/10: a lista em 25 -> 25, a cadeia de delegacao do detector por AST, a cegueira DECLARADA do selo e as duas perguntas de lei que sobraram) + logs/placar_estrutural/contratos_20261008.txt (o **15/20** pela funcao real, com as 5 que faltam nomeadas, as 2 PROIBIDAS reconhecidas por `familias_sem_cadastro()` x `CONTRATOS[-1]` -- a mesma autoridade que o `total()` desconta, nunca uma lista a mao -- e a conferencia `verdes + falta == total` fechando, 08/10) + logs/placar_estrutural/numeros_do_r6_20261008.txt (TODO numero que esta celula publica, perguntado a sua autoridade: 4 dos 8 estavam velhos -- 14/20, 6 atingiveis, 27 da varredura e 122 fora de porta) + logs/placar_estrutural/red_frase_do_juiz_20261008.txt (o RED que evidencia a cura: `SELO=VERMELHO falhas=1`, o juiz em 15/20 e a prosa em 14/20) + logs/placar_estrutural/censo_escritas_20261008.txt (o censo de escritas da arvore VIVA, uma arvore so para portas e sitios: chamado 133 sitios, 12 na porta, **121** FORA em 49 arquivos -- o "antes" do pouso da raia-chamado) + logs/placar_estrutural/contratos_20261005_turno.txt (o **14/20** pela funcao real, com a familia turno/marcos a ZERO pendente e as 6 que faltam nomeadas, 05/10) + logs/r6_dinheiro/red_col221_10.txt (a reatividade) + logs/placar_estrutural/k8_fechamento_20261004.txt (o item (3) depois do K8: os 15 pendentes um a um com zona e pergunta, por `fora_de_autoridade` e `verdes()` chamadas na COPIA mesclada, 04/10 15:0x) + logs/placar_estrutural/k5_fechamento_20261004.txt (o item (3) depois do K5, 04/10 18:0x: 15 -> **13** e a pergunta K5 a ZERO, com os 4 que sairam um a um -- 3 por CURA e 1 por MAL ARQUIVADO -- e o ANTES lido de `git show HEAD:`) + logs/placar_estrutural/contratos_20261004_teto20.txt (o **13/20** pela funcao real, com a aritmetica 7x3+1-2 aberta, as 7 que faltam nomeadas, as 13 verdes uma a uma e as 2 celulas que a lei PROIBE -- O135, 04/10) + logs/placar_estrutural/contratos_20261004.txt (a sonda das 05:4x, quando o denominador ainda era 22: as 19 celulas da MATRIZ + o GLOBAL e os PENDENTES por familia) + logs/placar_estrutural/contratos_20261003.txt (as 21 celulas + o GLOBAL, as allowlists e os pendentes nomeados, 3 sondas completas, sem truncar) + core/contratos_estruturais.py::linha_do_placar e ::total() (o N/20 de hoje) |

### TERMOMETRO (L-114) -- pergunta de VALOR, com cadencia de 7 dias

**veredito do placar: AMARELO** -- termometro vencido (7 dias ou mais sem medir): R1

| | resultado | numero de hoje | medido em | prazo | cadencia |
|---|---|---|---|---|---|
| **R1** | todo dia-colab divergente do E6 recebe UM dono -- ESTRUTURA, CADASTRO ou BATIDA -- pelas autoridades que ja existem, e as tres somam o total | REMEDIDA 24/11 na SOMBRA (dump 05:38), aval REMEDE-R1-ESPELHO-VERDADE-2411-1015: UMA execucao do e6_oraculo por competencia, tabela e CSV do MESMO julgamento (CSV_POR_DONO = tabela nas duas). **10/2026** (21/09-20/10): BATE 7203 de 7521 = 95,8%; divergentes 318 dia-colab / 146 colabs = ESTRUTURA 26 (88,4 h, 16) + CADASTRO 75 (295,0 h, 31) + BATIDA 217 (1021,0 h, 117), SOMA 318 = classes 318. **11/2026** (21/10-20/11, janela inteira): BATE 7372 de 7763 = 95,0%; 391 / 164 colabs = ESTRUTURA 37 (152,9 h, 25) + CADASTRO 79 (315,3 h, 37) + BATIDA 275 (1473,0 h, 129), SOMA 391 = classes 391. Dias impares: 10 -> 361 (148 BATE, 213 DIVERGE; 212 impar no conjunto do dia, 1 so pelo corte do oraculo); 11 -> 435 (155 BATE, 280 DIVERGE; 276 / 4). Sem afirmacao do espelho (o oraculo nao tem contador de nome sem previsao; estes sao os que existem): dia_sem_lavratura_no_espelho 8912 / 8808, dia_isento_ou_ausencia 1878 / 1683, dia_sem_trabalho_ambos 151 / 151, esp_desconta_janela_declarada 258 / 288. ANTES (06/11, 6 partes): 10 -> 303 = 26 + 78 + 199, BATE 95,95%; 11 -> 201 = 9 + 72 + 120 ate o dump de 06/11 (janela PARCIAL, nao comparavel com a de hoje). Lista nominal dos dias ESTRUTURA (26 na 10, 37 na 11) na fonte_do_medido; col950 (1 dia na 11) e colab de teste. O QUE ESTA MEDICAO NAO RESPONDE: causa e destino de cada dia de ESTRUTURA -- cenario na BATERIA ou linha na lista do admin -- nao foram medidos aqui, e nenhum destino e afirmado por esta linha | 2026-12-04 | **VENCIDO** | e6_oraculo por competencia ABERTA 1x por semana E depois de cada pouso de obra de calculo; cada dia de dono ESTRUTURA novo vira cenario na BATERIA ou linha na lista do admin, nunca fica sem destino |

_A data sai do NOME do arquivo da fonte declarada em `fonte_do_medido` (`bin/gerar_estado.py::_medido_em`), nunca do mtime e nunca do proprio placar -- o modulo e puro e data literal nele e PROIBIDA (SELO-SEM-DATA-CRAVADA)._

_Fonte de cada numero em `core/placar_estrutural.py` (campo `fonte`): o placar diz tambem COMO se re-mede, porque numero sem fonte envelhece em silencio -- foi o defeito que o proprio R4 descobriu (o selo existia e ninguem o rodava)._

## PLACAR ESPELHO-VERDADE (programa O54; fecho V0-V4)

| etapa | feitos | itens do programa |
|---|---:|---|
| **E1** PREVISAO INTEGRA | **2/4 = 50%** | selos de frota = 0: vinculo com fim<inicio; 12x36 com 3+ trabalha seguidos; dia de colab ativo sem previsao ou |
| **E3** MOTOR PELO JUIZ | **8/10 = 80%** | o motor le periodos do juiz da batida e jornada do juiz do previsto; DIFF no RELATO + `!` |
| **E4** LEITORES NO MESMO NUMERO | **4/5 = 80%** | selo tela == PDF == fechamento == TXT na frota, 0 divergencia |
| **E5** FECHAMENTO ONLINE | **1/2 = 50%** | fechamento = LEITURA; `recalcular` deixa de existir; so atos persistem |
| **E6** CERTIFICACAO POR ORACULO INDEPENDENTE | **5/8 = 62%** | 0 divergencia nao explicada + 0 dia sem previsao + 0 periodo fora do juiz |

| etapa | item | estado | prova |
|---|---|---|---|
| E1 | nascer com data_fim < data_inicio e RECUSADO pelo banco (nao so pelo servico | FEITO | corte 27/09 02:0x: CHECK `ec_vigencia_fim_nunca_antes_do_inicio` NOT VALID (escala/0041); selo `escala.tests.test_vigencia_constraint_e_o_juiz` (15 ca |
| E1 | o passivo de vigencia impossivel que ja existe -- lista que so encolhe | em curso | O91 FECHADA por corte Ronald 27/09 10:3x ("nao instala"): o cron `lavrar_vigencia_impossivel` -- o contador desta porta -- segue DECLARADO e instalado |
| E1 | celula de trabalho sem previsao valida | em curso | TERMOMETRO R1 24/11: espelho 0 com trabalho no oraculo = 35 (10/2026) e 42 (11/2026, aberta); o previsto_cego nao entrou nesta medida. Chave `esp_zero |
| E1 | qual vinculo vale no dia tem UM juiz (CelulaDia.escala_geradora) | FEITO | O69 aplicada em 09: 654,74 h; `escala/alimentacao.py::vinculo_do_dia`; selo `ponto.tests.test_vinculo_do_dia_pela_celula` (8 casos) |
| E3 | o MARCO manda, nunca o tipo gravado | FEITO | selo `ponto.tests.test_e3_completa_o_marco_manda` + `test_selo_motor_nao_pareia_pelo_tipo_gravado`; aplicada em 09 |
| E3 | jornada do dia vem de minutos_previstos_do_dia, nunca de minutos_jornada | FEITO | HAIKU `jornada_de_fonte_lixo` (lavrar_jornada_lixo, 11 acessos em 4 arquivos) |
| E3 | os leitores de turno tambem perguntam ao juiz da batida (O65) | FEITO | O65 aplicada: dinheiro ZERO, turnos abertos 806 -> 744; selo `SeloLeitorDeTurnoTambemLeAAtaTest` |
| E3 | a jornada pertence ao dia de INICIO, nas tres derivacoes (O76) | FEITO | O76: `MotorBase._dia_do_turno` passa a servir o MotorBase; RED col382 DSR perdido=1 -> ok=1; aplicada 27/09 |
| E3 | o dia que a ata nao explica nao e pago pelo plano B em silencio (O68b) | FEITO | O68b-PAPEL no ar 27/09 13:2x (smoke no worker servido). O motor passou a ser ALIMENTADO com o papel da ata (`turnos_via_autoridade`), e o vao da ata d |
| E3 | colab com turno aberto em massa (o motor nao fecha o par, a tela tambem nao  | em curso | TERMOMETRO R1 24/11: dia impar comparado 361 (10/2026) e 435 (11/2026, aberta); dos impares que DIVERGEM, 32 e 40 fora da faixa piso..teto. Chaves `di |
| E3 | os 30 separados do corte (b) seguem no motor VELHO no gravado de 09 | **espera Ronald** | remedido pelo chat 24/10 (leitura do HEAD): a 09 esta com o Gabriel (AVAIS #2) |
| E3 | a ata do intermitente (coluna posicional, sem marco) tambem da o papel (O84) | FEITO | O84 commitada 27/09 14:5x (`b93b05b0`), suite 8.452 OK. `periodos_do_dia` aprende a forma `·I1..·In` que `escala/utils.py:962` ja escreve COM o papel; |
| E3 | o motor nunca altera os objetos que recebe -- mesma entrada, mesmo resultado | FEITO | O89 no ar 27/09 10:02 com a L-093. `_copia_de_trabalho` em 4 sitios; o pareador carimbava `_intra_dur`/`_eco_flush` na Batida do chamador e o fechamen |
| E3 | no turno partido sem intervalo declarado, a volta da pausa nao e atraso (O73 | FEITO | remedido pelo chat 24/10 (leitura do HEAD): `ponto/motor_calculo_v2.py:2468` + selo `ponto/tests/test_o73_volta_do_intervalo.py` |
| E4 | o cartao PDF desenha o mesmo que a tela | FEITO | `pdf_x_espelho_divergentes` = 0 em 199 colabs (sombra, pos-O69) |
| E4 | o cartao e o TXT no mesmo numero | FEITO | `cartao_x_txt_divergentes` = 0 na competencia 09 |
| E4 | o topo do cartao e a SOMA das linhas | FEITO | RE-MEDIDO 28/09 01:1x, depois da O96 e do recalculo inteiro de 09: **19 -> 18 divergentes >1 h no universo do TXT (205)**, e o unico curado (col843) f |
| E4 | colunas Atraso e Saida antecipada lendo a folha (O51b) | FEITO | remedido pelo chat 24/10 (leitura do HEAD): `templates/ponto/espelho.html:255` (B1) le `dia.rubricas` |
| E4 | o tipo de escala exibido sai da DEFINICAO, nao do rotulo gravado | em curso | remedido pelo chat 24/10 (leitura do HEAD): falta a pilula de `templates/escala/tipos_lista.html:42` ler `desenho_do_turno` -- fila 2, tela |
| E5 | a 09 lida da celula, sem gravado envelhecendo | em curso | remedido pelo chat 24/10 (leitura do HEAD): O48 passo 6 no ar 19/10; falta o status encerrado |
| E5 | todo toque em competencia exportada deixa trilha (L-113 cl.1) | FEITO | queda da recusa em 10/10 pelo `!`: `recalcular_fechamento_mes` nao levanta mais, e o `logger.warning` dele carimba competencia, empresas e motivo em T |
| E6 | calculador independente do motor, dia a dia | FEITO | `/tmp/e6b.py` roda e publica CSV; metodo VALIDADO em 27/09 (erro real no campo comparado, medido em 1,0 h contra vao de 87 h) |
| E6 | com batidas COMPLETAS, espelho e oraculo batem (divergencia aqui e bug nosso | em curso | TERMOMETRO R1 24/11: todo dia comparado, impar incluso, bate 95,8% (7203/7521) na 10 e 95,0% (7372/7763) na 11; ESTRUTURA 26/88,4h/16 e 37/152,9h/25.  |
| E6 | dia de batidas IMPARES aparece EM ABERTO com o que falta, nunca com numero | FEITO | remedido pelo chat 24/10 (leitura do HEAD): R3 com 0 dia mudo, O130 `d1689254` |
| E6 | a 09 so exporta colab certificado pelo oraculo | em curso | TERMOMETRO R1 24/11: colabs divergentes (uniao) 146 na 10 = E16/C31/B117 e 164 na 11 = E25/C37/B129 (colabs por dono; um colab pode ter mais de um don |
| E6 | o oraculo compara contra espelho INTEGRO, nao contra o builder | FEITO | remedido pelo chat 24/10 (leitura do HEAD): O81 fechada 28/09, builder 96 -> 0 |
| E6 | dia de batida impar nao fica fora da certificacao em silencio | FEITO | TERMOMETRO R1 24/11: impares comparados 361 = 148 batem + 213 divergem (10) e 435 = 155 + 280 (11); dias excluidos antes da comparacao nao medidos. Do |
| E6 | o piso de horas que o oraculo acusa tem causa por colab | em curso | TERMOMETRO R1 24/11: donos fecham o total -- 26+75+217 = 318 de 318 (10) e 37+79+275 = 391 de 391 (11); causa dos 26+37 de ESTRUTURA nao nomeada aqui  |
| E6 | hora de folga trabalhada sem escala certa entra em horas_trabalhadas | FEITO | aplicada em 09: +431,90 h em 11 colabs, HE em zero, 0 saem do TXT; reversao logs/apply_folga_antes.json |

**E6 -- calculador independente (`/tmp/e6b.py`), ultima rodada 2026-12-04 21:59 (sombra 2026-12-04T03:39):** **95.5% dos dias BATEM** (ate 10 min) em 7811 dias comparados; 157 colabs com divergencia.

## painel da sessao (ultimas 40 linhas)

```
  ├───────────────────────────────────┼────────────────────────────────────────────────────────────┼───────────────────────────────────┤
  │                                   │ O verificador achou 2 bloqueios no mesmo arquivo pela      │ Construção (n1f) e script da      │
  │ MOTOR-LE-O-TURNO                  │ segunda vez. O laço decidiu, pela lei já escrita,          │ medida de frota, ambos no Codex   │
  │                                   │ redesenhar o fechamento do par.                            │                                   │
  ├───────────────────────────────────┼────────────────────────────────────────────────────────────┼───────────────────────────────────┤
  │                                   │ O construtor foi cortado pelo limite de tempo, já no       │ Controle e teste vermelho na      │
  │ PREVISTO-ZERADO-SEM-GUARDA        │ encerramento. O código está gravado na cópia (f5abf8fe8) e │ pista, mutantes no Codex          │
  │                                   │  ainda não foi testado.                                    │                                   │
  ├───────────────────────────────────┼────────────────────────────────────────────────────────────┼───────────────────────────────────┤
  │                                   │ Os 4 bloqueios anteriores fecharam. Surgiu 1 novo: em      │                                   │
  │ UI-SETAS-CLASSE                   │ Exportar, trocar a empresa deixa na tela o Raio-X da       │ Volta s14 no Codex                │
  │                                   │ anterior.                                                  │                                   │
  ├───────────────────────────────────┼────────────────────────────────────────────────────────────┼───────────────────────────────────┤
  │                                   │ Um teste falha porque a justificativa nasce rejeitada. Em  │                                   │
  │ APP-MENSAGENS-MSG-0               │ produção, nenhuma das 54 com entrada e saída foi rejeitada │ Diagnóstico na fila da pista      │
  │                                   │  pelo sistema na hora do envio. Suspeito do cadastro usado │                                   │
  │                                   │  no teste, mas falta provar.                               │                                   │
  ├───────────────────────────────────┼────────────────────────────────────────────────────────────┼───────────────────────────────────┤
  │                                   │                                                            │ Script da medida; se o efeito for │
  │ INTERVALO-PRE-ASSINALADO-CONTRATO │ A conferência do aval saiu vermelha: falta medir o efeito. │  pequeno e nada exportado estiver │
  │                                   │  Há só 1 ou 2 colaboradores candidatos por competência.    │  errado, vira aviso ou cadastro,  │
  │                                   │                                                            │ não obra                          │
  ├───────────────────────────────────┼────────────────────────────────────────────────────────────┼───────────────────────────────────┤
  │ AUDITA-REGISTROS                  │ Todos os lotes foram colhidos.                             │ Rodar 11 sondas e trazer o resumo │
  ├───────────────────────────────────┼────────────────────────────────────────────────────────────┼───────────────────────────────────┤
  │ BO-ROTULO-TERCEIRO-VOCABULARIO    │ Mutantes e volta do meio em curso.                         │ Verificador e suíte inteira       │
  └───────────────────────────────────┴────────────────────────────────────────────────────────────┴───────────────────────────────────┘

  A limpeza das cópias de trabalho sem uso continua parada, esperando sua decisão. São 494 cópias (45,85 GiB), e o disco está em 80%. A
  lista está em logs/LIMPEZA-3-ORIGEM-1212-2010/seco4, e a guarda é conferida de novo em cada cópia na hora de apagar.

  Posso apagar as 494 cópias de trabalho dessa lista?

* Infusing… (running Stop hooks… 0/2 · 8m 25s · ↓ 21.4k tokens)
                                                                                                                        auto-compact next
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
❯ 
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  ctx 206k 7d 44%
  ⏵⏵ auto mode on · 1 shell · esc to interrupt · ↓ to manage
```
