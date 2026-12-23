# Sincronização manual do Vault com GitHub

Este documento substitui as tarefas básicas do plugin **Obsidian Git** por comandos Git executados manualmente no terminal.

## 1. Dados do repositório

- **Pasta do Vault:** `~/MainDir/02_areas/obsidian_vaults/vault-campanha-rpg-solo`
- **Repositório remoto:** `git@github.com:Gilmar1/campanha-rpg-solo.git`
- **Branch:** `main`

A configuração inicial do Git, o vínculo com o GitHub e a integração dos históricos já foram concluídos. **Não é necessário repetir `git init`, `git remote add` ou `--allow-unrelated-histories`.**

## 2. Rotina normal de sincronização

Execute esta sequência sempre que quiser sincronizar suas alterações com o GitHub.

### Passo 1 — Abrir a pasta do Vault no terminal

```bash
cd ~/MainDir/02_areas/obsidian_vaults/vault-campanha-rpg-solo
```

### Passo 2 — Conferir o estado atual

```bash
git status
```

Veja se existem arquivos modificados, novos ou removidos.

Pular
### Passo 3 — Buscar alterações do GitHub

```bash
git pull --rebase origin main
```

Isso busca as atualizações remotas e aplica suas alterações locais depois delas, evitando criar um commit de merge em toda sincronização.

Se aparecer um conflito, **pare aqui** e resolva o conflito antes de continuar. Não use `push --force`.

### Passo 4 — Preparar as alterações locais

```bash
git add -A
```

Esse comando prepara arquivos novos, modificados e removidos para o próximo commit. As regras do `.gitignore` continuam sendo respeitadas.

Pular
### Passo 5 — Conferir o que será registrado

```bash
git status
git diff --cached
```

Confira a lista e o conteúdo das alterações preparadas. Se algum arquivo não deveria entrar no repositório, retire-o da preparação com:

```bash
git restore --staged "caminho/do/arquivo"
```

Esse comando retira o arquivo do próximo commit, mas mantém o arquivo no computador.

### Passo 6 — Registrar as alterações em um commit

```bash
git commit -m "Atualiza arquivos da campanha"
```

O commit cria um registro local das alterações. Você pode substituir a mensagem entre aspas por uma descrição curta do que mudou.

Se o Git informar `nothing to commit`, não há alterações preparadas para registrar; siga para o passo seguinte apenas se quiser conferir o envio.

### Passo 7 — Enviar os commits ao GitHub

```bash
git push origin main
```

### Passo 8 — Confirmar a sincronização

```bash
git status
```

Quando estiver tudo sincronizado, o Git deverá informar que a branch está atualizada com `origin/main` e não há alterações pendentes.

---

## 3. Versão resumida para o dia a dia

Depois de entender a rotina acima, estes são os comandos principais, executados **um por vez e na ordem indicada**:

```bash
cd ~/MainDir/02_areas/obsidian_vaults/vault-campanha-rpg-solo
git status
git pull --rebase origin main
git add -A
git status
git diff --cached
git commit -m "Atualiza arquivos da campanha"
git push origin main
git status
```

Confira o resultado de `git status` e `git diff --cached` antes do commit. Se não houver alterações para registrar, pule o comando `git commit`.

## 4. Sobre a senha da chave SSH

Ao acessar o GitHub, o terminal pode solicitar a passphrase da chave:

```text
Enter passphrase for key '/home/retzuh/.ssh/github_campanha_rpg':
```

Digite a senha da chave SSH. Enquanto a senha não estiver armazenada por um agente SSH, essa solicitação poderá aparecer em operações de rede, como `pull` e `push`.

A passphrase não é a senha da conta GitHub.

## 5. Atenção aos arquivos do Vault

O `.gitignore` atual exclui alguns arquivos locais, incluindo:

- `.obsidian/workspace.json` — estado local das abas e janelas.
- `.obsidian/plugins/` — arquivos internos dos plugins.
- `.trash/` — lixeira do Obsidian.
- Arquivos temporários e lixo do sistema.

As configurações compartilháveis do Obsidian que já foram adicionadas ao repositório continuam sendo versionadas.

### Arquivo de teste.md

No momento da configuração, `Arquivo de teste.md` apareceu como arquivo não monitorado.

O comando `git add -A` irá incluí-lo no próximo commit. Se for apenas um arquivo temporário, não o adicione: você pode apagá-lo ou acrescentar `Arquivo de teste.md` ao `.gitignore`.

## 6. Comandos de consulta e recuperação

### Ver o histórico recente

```bash
git log --oneline --graph --decorate -10
```

### Ver alterações ainda não preparadas

```bash
git diff
```

### Ver alterações já preparadas para commit

```bash
git diff --cached
```

### Ver os endereços remoto configurados

```bash
git remote -v
```

### Verificar a autenticação SSH

```bash
ssh -T git@github.com
```

Uma autenticação bem-sucedida costuma exibir uma mensagem semelhante a:

```text
Hi Gilmar1! You've successfully authenticated, but GitHub does not provide shell access.
```

## 7. Cuidados importantes

- Faça `pull` antes de preparar e enviar suas alterações.
- Confira o que será incluído antes de executar `git commit`.
- Não use `git push --force` como solução para erros comuns de sincronização.
- Não coloque senhas, tokens, chaves privadas ou outros segredos dentro do Vault versionado.
- Se aparecer uma mensagem de conflito ou erro que você não reconheça, pare e examine a mensagem antes de executar outros comandos.

**Resumo:** `pull` busca atualizações, `add` prepara arquivos, `commit` registra as alterações e `push` envia os commits ao GitHub.
