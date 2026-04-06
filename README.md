# Atividade Apache2 — Administração e Gerência de Redes - Davi Pinheiro Teixeira

Configuração de servidor HTTP Apache2 no WSL com UserDir e autenticação de acesso.

---


## 1. Instalar e iniciar o Apache
```bash
sudo apt-get install apache2 -y
sudo service apache2 start
```

---

## 2. Habilitar o módulo UserDir
```bash
sudo a2enmod userdir
sudo service apache2 restart
```

---

## 3. Criar o diretório público do usuário
```bash
mkdir ~/public_html
chmod 755 ~/public_html
chmod 755 /home/$USER
```

---

## 4. Criar a página pública
```bash
nano ~/public_html/index.html
```

---

## 5. Adicionar configuração no apache2.conf
```bash
sudo nano /etc/apache2/apache2.conf
```

Adicionar no final do arquivo:
```apache
<Directory /home/*/public_html>
    Options Indexes FollowSymLinks
    AllowOverride AuthConfig
    Require all granted
</Directory>
```

---

## 6. Criar o diretório privado
```bash
mkdir ~/public_html/privado
nano ~/public_html/privado/index.html
```

---

## 7. Criar o .htaccess para autenticação
```bash
nano ~/public_html/privado/.htaccess
```

Conteúdo:
  AuthName "Acesso restrito. Digite o login e a senha."
  AuthType Basic
  AuthUserFile /home/SEU_USUARIO/public_html/privado/.users
  require valid-user

---

## 8. Criar usuário e senha
```bash
htpasswd -c ~/public_html/privado/.users admin
```

---

## 10. Testar no navegador

| URL | Resultado |
|-----|-----------|
| `http://localhost/davi/` | Página pública |
| `http://localhost/davi/privado/` | Pede login e senha |
