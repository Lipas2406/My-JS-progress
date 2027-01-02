# Deploy da agenda na VM: aulas 166 e 167 (NGINX e edição do site)

Sessão de estudo de 01/01/2027. São as minhas respostas às perguntas de fixação, com os comandos que eu rodei.

## O que ficou pronto

- O NGINX na frente da agenda, como proxy reverso: a porta 80 da VM entrega para o Node na 3000.
- O título do site editado no PC e publicado por `git push` e `git pull`.
- A parte de HTTPS da aula ficou de fora, porque precisa de um domínio público.

## Comandos que eu usei

```bash
# no servidor
sudo nano /etc/nginx/sites-available/agenda
sudo ln -s /etc/nginx/sites-available/agenda /etc/nginx/sites-enabled/agenda
sudo nginx -t
sudo systemctl reload nginx

# no PC
git add .
git commit -m "troca o título da navbar"
git push agenda master
ssh servidor 'git -C /home/lipas/agenda pull agenda master'
```

O centro da configuração do NGINX:

```nginx
server_name localhost;

location / {
	proxy_pass http://localhost:3000;
}
```

## Perguntas e respostas

**O que o NGINX faz na frente da agenda?**
O NGINX serve de porteiro: recebe as requisições do navegador, envia para o Node e devolve as respostas dele ao navegador.

**Como uma edição sai do PC e aparece no site?**
Eu faço a edição e salvo os arquivos. No Bash, na pasta do projeto, adiciono tudo, escrevo o texto do commit e mando as alterações pelo `git push` para o `repo-agenda`. Então acesso o servidor pelo `ssh`, referencio o caminho pelo Git e faço o `pull` na `agenda`.

**Com o `pm2 stop agenda`, o que a porta do NGINX mostra?**
Aparece um erro (502 Bad Gateway), porque o NGINX continua de pé, mas ninguém responde na 3000.
