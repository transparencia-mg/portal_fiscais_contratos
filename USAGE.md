# Rotina mensal: fiscais de contratos

Passo a passo para incluir a planilha do mês no portal e mandar ao sistema dos gestores
os contratos que vieram sem fiscal.

Os comandos rodam no **Git Bash**. Em todos eles, troque `MES` pelo mês do arquivo
(por exemplo, `dezembro2026`), escrito exatamente como no nome do arquivo.

## Onde fica cada coisa

| O quê | Onde |
| --- | --- |
| Portal (dashboard) | `G:/Meu Drive/CGE/bi_atualizacao/portal_fiscais_contratos` |
| Planilhas publicadas | pasta `upload` do portal |
| Arquivo do mês, `_tratada.xlsx`, cópias e relatórios | `G:/Meu Drive/CGE/mensal_fiscais/originais` |
| Scripts | `C:/cge/fiscais-contratos/scripts` |
| Sistema dos gestores | https://fiscais-contratos.kbomfa.workers.dev |
| Administração do sistema | https://fiscais-contratos.kbomfa.workers.dev/admin |

Antes de começar, salve a planilha do mês em `mensal_fiscais/originais`. Pode ser `.xlsx` ou `.csv`.

---

## 1. Tratar a planilha do mês

```
cd "G:/Meu Drive/CGE/bi_atualizacao/portal_fiscais_contratos"
git pull
python "C:/cge/fiscais-contratos/scripts/tratar_planilha_mensal.py" "G:/Meu Drive/CGE/mensal_fiscais/originais/RelatorioInternoContratos MES" upload
```

Gera `RelatorioInternoContratos MES_tratada.xlsx` na pasta `originais`.

> **Atenção:** rodar este passo de novo **sobrescreve** o `_tratada.xlsx` e apaga as correções
> feitas no passo 2.

## 2. Conferir (no Excel)

1. Abra o `_tratada.xlsx`.
2. Na aba **Revisar**, comece pelas linhas de prioridade **Alta**. Corrija direto na coluna
   **Sugestão**, no formato `Nome Completo - MASP 1234567-8, Nome Completo - MASP 1234567-8`.
3. Fiscal sem número pode ficar como `MASP ???`: ele não entra no portal e o gestor completa no sistema.
4. **Salve e feche** o arquivo.

## 3. Incluir na planilha do ano e verificar

```
cd "G:/Meu Drive/CGE/bi_atualizacao/portal_fiscais_contratos"
python "C:/cge/fiscais-contratos/scripts/incluir_mes.py" "G:/Meu Drive/CGE/mensal_fiscais/originais/RelatorioInternoContratos MES_tratada.xlsx" upload
python "C:/cge/fiscais-contratos/scripts/verificar_planilhas.py" upload
```

- O `incluir_mes.py` usa o que estiver na coluna Sugestão da aba Revisar. Ele não duplica
  contratos que já estão na planilha, então pode rodar de novo sem problema.
- Se o verificador mostrar **"Tudo certo"**, siga para o passo 4.
- Se mostrar **"ATENÇÃO"**, abra o `verificacao_AAAA-MM-DD.xlsx` gerado na pasta do portal,
  corrija os contratos apontados na planilha da pasta `upload` e rode o verificador de novo.

## 4. Publicar no portal

```
git add upload
git commit -m "Contratos de MES"
git push
```

Use sempre `git add upload`, e não `git add .`, para não enviar o arquivo de verificação.

## 5. Mandar ao sistema dos gestores

```
cd /c/cge/fiscais-contratos
python scripts/gerar_seed.py "G:/Meu Drive/CGE/bi_atualizacao/portal_fiscais_contratos/upload" carga/seed.sql "G:/Meu Drive/CGE/mensal_fiscais/originais/RelatorioInternoContratos MES_tratada.xlsx"
git add carga/seed.sql
git commit -m "Contratos de MES"
git push
```

No GitHub, aba **Actions** do repositório `fiscais-contratos`, espere o ✅ de
**Carregar contratos**. Depois avise os gestores que há contratos para completar.

---

## 6. Uma ou duas semanas depois: trazer as correções dos gestores

1. Em `/admin`, deixe o ano em **Todos os anos**, preencha **Só o que mudou desde** com a data
   da última vez e clique em **Baixar CSV**. Salve o arquivo em `mensal_fiscais/originais`.
2. Aplique, verifique e publique (troque `NOME_DO_CSV` pelo nome do arquivo baixado):

```
cd "G:/Meu Drive/CGE/bi_atualizacao/portal_fiscais_contratos"
git pull
python "C:/cge/fiscais-contratos/scripts/aplicar_correcoes.py" "G:/Meu Drive/CGE/mensal_fiscais/originais/NOME_DO_CSV.csv" upload "G:/Meu Drive/CGE/mensal_fiscais/refazer_resultado.xlsx" "G:/Meu Drive/CGE/mensal_fiscais/originais/*_tratada.xlsx"
python "C:/cge/fiscais-contratos/scripts/verificar_planilhas.py" upload
git add upload
git commit -m "Correções dos gestores"
git push
```

Contratos que já estão na planilha têm só a célula de fiscais trocada. Contratos que estavam
sem fiscal entram com a linha completa.

---

## Regras importantes

- **Feche o Excel** antes de rodar qualquer script que altere planilhas.
- Depois que o sistema estiver no ar, corrija fiscais **só pelo sistema** (na página inicial,
  entre como **Administração (CGE)**). Correção feita direto na planilha pode ser sobrescrita
  por uma correção posterior de um gestor.
- Cada script que altera planilhas guarda antes uma cópia em `mensal_fiscais/originais/backup`.

## Quando der erro

| Mensagem | O que fazer |
| --- | --- |
| `Feche o arquivo ... no Excel` | Feche a planilha e rode de novo. Nada foi alterado. |
| `Não encontrei o arquivo` | O script lista os arquivos da pasta; copie o nome exato. |
| `No such file or directory` com um `_tratada.xlsx` | O passo 1 não terminou; rode o passo 1 de novo. |
| ❌ na aba Actions do GitHub | Abra a execução, clique no passo vermelho e copie o erro. |
