# Relatório de Achado de Segurança — Envio de Senhas sem Criptografia

## 1. O que é
A página de login da aplicação envia o e-mail e a senha do usuário pela rede em texto puro (sem criptografia), utilizando o protocolo HTTP comum em vez de HTTPS. Isso permite que qualquer pessoa interceptando a conexão leia as credenciais exatamente como foram digitadas.

## 2. Onde está
* **Ambiente:** Contêiner local OWASP Juice Shop (`bkimminich/juice-shop`)
* **URL / Endpoint afetado:** `http://localhost:3000/rest/user/login` (acionado pela tela `http://localhost:3000/#/login`)
* **Porta:** `3000/tcp`

## 3. Como reproduzir
Siga os passos abaixo para repetir o teste do zero:

1. **Suba o ambiente vulnerável** criando um arquivo `docker-compose.yml` com o conteúdo abaixo e executando `docker compose up -d` no terminal (ou iniciando a imagem `bkimminich/juice-shop` mapeada na porta `3000` pelo Docker Desktop):
   ```yaml
   services:
     juice-shop:
       image: bkimminich/juice-shop
       container_name: alvo-juice-shop
       ports:
         - "127.0.0.1:3000:3000"
   ```
2. **Inicie a captura de rede:** Abra o **Wireshark**, selecione a interface de rede local (**`Adapter for loopback traffic capture`** no Windows ou **`lo`** no Linux) e digite `http` na barra de filtro superior, apertando **Enter**.
3. **Gere o tráfego de login:** Abra o navegador em `http://localhost:3000/#/login`, digite um e-mail e uma senha de teste (ex: `teste@exemplo.com` e `SenhaTeste123`) e clique em **Log in**.
4. **Inspecione o pacote capturado:** Volte ao Wireshark, localize a linha **`POST /rest/user/login HTTP/1.1`**, clique com o botão direito sobre ela e selecione **Follow > HTTP Stream**.
5. **Confirme a falha:** Na janela que abrir, observe no final do texto os campos `"email"` e `"password"` exibidos de forma legível.

## 4. Qual o impacto
Qualquer pessoa conectada à mesma rede Wi-Fi pública (como em cafés, aeroportos ou hotéis) ou posicionada no caminho da conexão pode capturar o login e a senha dos clientes e administradores. Com essas credenciais em mãos, um invasor assume o controle total das contas afetadas, podendo acessar dados pessoais, realizar compras fraudulentas ou comprometer a administração da loja.

## 5. Como corrigir
1. **Habilitar HTTPS (TLS):** Configurar um certificado digital SSL/TLS (via proxy reverso como Nginx ou Caddy na frente da aplicação) para criptografar toda a comunicação entre o navegador e o servidor.
2. **Bloquear tráfego HTTP puro:** Redirecionar automaticamente qualquer tentativa de acesso via HTTP para HTTPS e ativar o cabeçalho de segurança **HSTS** (*HTTP Strict Transport Security*) para impedir que o navegador envie dados sem criptografia.


<img width="723" height="283" alt="print_docker" src="https://github.com/user-attachments/assets/9734d609-834f-48cd-b484-55f6e064fd06" />

Contêiner do OWASP Juice Shop em execução localmente na porta 3000 via Docker.



<img width="380" height="374" alt="print_nmap" src="https://github.com/user-attachments/assets/ea158b55-8437-491f-bba3-55a5b25cbd71" />

 Varredura com Nmap confirmando a porta 3000/tcp aberta e acessível localmente.


<img width="673" height="361" alt="print_wireshark" src="https://github.com/user-attachments/assets/18683bed-6e5d-4b12-a112-76d3985dd415" />

Captura de tráfego HTTP (Follow HTTP Stream) revelando credenciais trafegando em texto puro na requisição POST.

