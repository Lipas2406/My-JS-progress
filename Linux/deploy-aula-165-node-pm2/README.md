# Deploy da agenda na VM: aula 165 (Node e PM2)

Sessão de estudo de 30/12/2026. São as minhas respostas às perguntas de fixação, com os comandos que eu rodei.

## O que ficou pronto

- Node 24 no servidor, os pacotes da agenda instalados e o `.env` enviado por `scp`.
- A agenda no ar pelo PM2, voltando sozinha depois de reiniciar a máquina (testado com `sudo reboot`).

## Comandos que eu usei

```bash
# no servidor
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs
cd ~/agenda && npm ci --omit=dev
sudo npm i -g pm2
pm2 start server.js --name agenda --node-args="--no-deprecation"
pm2 startup   # mostra uma linha com sudo, para copiar e colar
pm2 save

# no PC
scp .env servidor:agenda/.env
```

## Perguntas e respostas

**Se eu fechar o terminal, o site cai?**
O site continua no ar, porque o PM2 mantém o servidor aberto em segundo plano mesmo com o terminal fechado.

**Por que o `pm2 restart` é necessário depois de trocar o `.env`?**
Acredito que seja porque o Node só lê o `.env` uma vez, e precisa ser reiniciado para não tentar carregar dados do banco com a senha errada.

**O que aconteceria no reinício só com o `pm2 startup`, sem o `pm2 save`?**
Ele não saberia o que iniciar.
