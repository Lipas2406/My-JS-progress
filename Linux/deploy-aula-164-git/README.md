# Deploy da agenda na VM: aulas 160 a 164 (SSH e Git)

Sessão de estudo de 29/12/2026. São as minhas respostas às perguntas de fixação; onde eu errei, a correção vem embaixo.

## O que ficou pronto

- Login na VM por chave SSH, sem senha (`ssh servidor`), e NGINX respondendo no navegador.
- No servidor, o `repo-agenda` (`git init --bare`) e a `agenda`, com os arquivos do projeto.
- Caminho de uma mudança: `commit` e `push` no PC, `git pull agenda master` no servidor.

## Perguntas e respostas

**A pasta `agenda` do servidor muda logo depois do `push`?**
Não muda, porque eu precisaria dar um `git pull` no servidor para que ele receba as alterações, da mesma forma que com o GitHub.

**Mudei o `server.js` e dei só `git push`, sem `commit`. O que chega ao servidor?**
Chega a última versão commitada. Isso se for feito o `git pull` no servidor.

**Por que duas pastas no servidor?**
Não sei.
> Correção: o `--bare` guarda só o histórico (`HEAD`, `objects`, `refs`), sem os arquivos. A `agenda` é onde os arquivos aparecem.

**O `.env` está no servidor? O que acontece se eu ligar a agenda?**
Não. Ela não vai conectar na base de dados.

**Como o servidor consegue os pacotes sem o `node_modules`?**
Pelo Node, que vai instalar o `node_modules` de novo, e o `package.json` diz quais são.
> Correção: quem instala é o `npm`.

**Por que o endereço é `servidor:repo-agenda` no PC e `/home/lipas/repo-agenda` no servidor?**
Porque um é virtual e outro é de uma pasta local.
> Correção: é a mesma pasta, vista de fora (precisa do nome da máquina) e de dentro. Sem o `servidor:`, o Git procura a pasta no próprio PC e dá erro.

**Fiz `commit`, `push` e `pull`, e o site continua na versão velha. O que faltou?**
Um Ctrl+F5 para reiniciar a aplicação.
> Correção: Ctrl+F5 recarrega o navegador. Quem precisa reiniciar é o Node, que lê o `server.js` uma vez, ao ligar. O CSS é lido do disco a cada visita.

**Apaguei a `agenda` do servidor. Perdi o projeto?**
Não perdi, porque, pela forma como eu estou atualizando o projeto no Git, dá para acessar a versão anterior e trazê-la de volta para a pasta.
> Complemento: o comando é `git clone`. Só o `.env` não volta.
