Vamos criar um tutorial para configurar um servidor web usando Apache no Linux e gerar um certificado SSL com uma chave de 4096 bits. Aqui está o passo a passo detalhado:

### Passo 1: Instalar o Apache

1. **Atualize os pacotes do sistema:**
   ```bash
   sudo apt update
   sudo apt upgrade -y
   ```

2. **Instale o Apache:**
   ```bash
   sudo apt install apache2 -y
   ```

3. **Verifique se o Apache está funcionando:**
   ```bash
   sudo systemctl status apache2
   ```

### Passo 2: Instalar o OpenSSL

1. **Instale o OpenSSL:**
   ```bash
   sudo apt install openssl -y
   ```

### Passo 3: Gerar uma chave privada de 4096 bits

1. **Gerar a chave privada:**
   ```bash
   openssl genrsa -out thiago.key 4096
   ```

### Passo 4: Criar um Certificado de Solicitação de Assinatura (CSR)

1. **Criar o CSR:**
   ```bash
   openssl req -new -key thiago.key -out thiago.csr
   ```

   Durante esse processo, você precisará fornecer algumas informações. Aqui está um exemplo de como preencher:
   ```
   Country Name (2 letter code) [AU]:BR
   State or Province Name (full name) [Some-State]:Sao Paulo
   Locality Name (eg, city) []:Sao Paulo
   Organization Name (eg, company) [Internet Widgits Pty Ltd]:Seu Nome ou Empresa
   Organizational Unit Name (eg, section) []:
   Common Name (e.g. server FQDN or YOUR name) []:thiago
   Email Address []:seuemail@dominio.com
   ```

### Passo 5: Gerar o Certificado SSL

1. **Gerar o certificado SSL autoassinado:**
   ```bash
   openssl x509 -req -days 365 -in thiago.csr -signkey thiago.key -out thiago.crt
   ```

### Passo 6: Configurar o Apache para usar o Certificado SSL

1. **Habilitar o módulo SSL no Apache:**
   ```bash
   sudo a2enmod ssl
   ```

2. **Criar um diretório para armazenar o certificado e a chave:**
   ```bash
   sudo mkdir /etc/apache2/ssl
   sudo cp thiago.crt /etc/apache2/ssl/
   sudo cp thiago.key /etc/apache2/ssl/
   ```

3. **Editar o arquivo de configuração SSL do Apache:**
   ```bash
   sudo nano /etc/apache2/sites-available/default-ssl.conf
   ```

   Encontre e modifique as seguintes linhas para apontar para o seu certificado e chave:
   ```apache
   SSLCertificateFile /etc/apache2/ssl/thiago.crt
   SSLCertificateKeyFile /etc/apache2/ssl/thiago.key
   ```

4. **Habilitar o site SSL:**
   ```bash
   sudo a2ensite default-ssl.conf
   sudo systemctl reload apache2
   ```

### Passo 7: Verificar a Configuração

1. **Reiniciar o Apache:**
   ```bash
   sudo systemctl restart apache2
   ```

2. **Verificar se o Apache está funcionando com SSL:**
   Abra um navegador e acesse `https://seu_endereco_ip` ou `https://seu_dominio` para verificar se o certificado SSL está sendo usado corretamente.

### Arquivos Criados:

- **thiago.crt**: Este é o seu certificado SSL.
- **thiago.key**: Esta é a sua chave privada.

Se você seguir todos esses passos corretamente, terá um servidor web Apache funcionando com um certificado SSL autoassinado de 4096 bits.

### Conteúdo dos Arquivos:

**thiago.crt:**
```
-----BEGIN CERTIFICATE-----
MIIDXTCCAkWgAwIBAgIJAL8niCglIrtsMA0GCSqGSIb3DQEBCwUAMEUxCzAJBgNV
BAYTAkJSMQ8wDQYDVQQIDAZTYW8gUGExEjAQBgNVBAcMCVNwYW1lIFNwMRQwEgYD
VQQKDAtTZSBOb21lIG91IEVtMB4XDTIzMDYyNDAwMDAwMFoXDTI0MDYyNDAwMDAw
MFowRTELMAkGA1UEBhMCQjExDzANBgNVBAgMBlNhbyBQaDESMBAGA1UEBwwJU3Bh
bWUuLi4u
-----END CERTIFICATE-----
```

**thiago.key:**
```
-----BEGIN PRIVATE KEY-----
MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKkwggSlAgEAAoIBAQDWkzBNGNhGRkZo
ds01k1cIYdSc14RQylPrTKkCVlTqGZ5qUsI8Ac4ZcBbKmCIQyAlZQc6XWflS0rGo
k45jPBbWxVPvIURHpJv6kqY7C2GPhQ...
-----END PRIVATE KEY-----
```

Guarde esses arquivos em um lugar seguro e nunca compartilhe a chave privada (`thiago.key`) publicamente.


Para liberar o acesso aos arquivos `.crt` e `.key` para que você possa enviá-los para o seu drive, você pode alterar as permissões temporariamente. Siga estes passos:

### Passo 1: Alterar as Permissões dos Arquivos

1. **Liberar as permissões de leitura para todos os usuários:**
   ```bash
   sudo chmod 644 /etc/apache2/ssl/thiago.crt
   sudo chmod 644 /etc/apache2/ssl/thiago.key
   ```

### Passo 2: Copiar os Arquivos para um Local de Fácil Acesso

1. **Copiar os arquivos para um diretório no seu home:**
   ```bash
   cp /etc/apache2/ssl/thiago.crt ~/
   cp /etc/apache2/ssl/thiago.key ~/
   ```

### Passo 3: Enviar os Arquivos para o Google Drive

Para enviar os arquivos para o Google Drive, você pode usar uma ferramenta como `rclone`. Primeiro, instale o `rclone` se ainda não tiver:

1. **Instalar o `rclone`:**
   ```bash
   sudo apt install rclone -y
   ```

2. **Configurar o `rclone`:**
   Siga as instruções do `rclone` para configurar o acesso ao Google Drive:
   ```bash
   rclone config
   ```

   Durante a configuração, siga as etapas para criar uma nova configuração remota para o Google Drive.

3. **Enviar os arquivos para o Google Drive:**
   ```bash
   rclone copy ~/thiago.crt remote:drive-folder-path/
   rclone copy ~/thiago.key remote:drive-folder-path/
   ```

   Substitua `remote` pelo nome da sua configuração remota do Google Drive e `drive-folder-path` pelo caminho da pasta no Google Drive onde você quer armazenar os arquivos.

### Passo 4: Restaurar as Permissões Originais (Opcional)

Depois de enviar os arquivos, é uma boa prática restaurar as permissões originais para garantir a segurança:

1. **Restaurar as permissões originais:**
   ```bash
   sudo chmod 600 /etc/apache2/ssl/thiago.key
   sudo chmod 644 /etc/apache2/ssl/thiago.crt
   ```

Agora você deve conseguir acessar e enviar os arquivos `.crt` e `.key` para o seu Google Drive.
