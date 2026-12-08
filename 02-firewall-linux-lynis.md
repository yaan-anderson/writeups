# Fortaleça um sistema Linux — Firewall do Sistema Desativado e Sem Regras

## 1. O que é
O servidor Linux estava operando com o firewall nativo (`iptables` / `UFW`) completamente desativado e sem nenhuma regra de filtragem de tráfego carregada. Isso deixa todas as portas e serviços ativos na máquina expostos diretamente a qualquer conexão na rede.

Para diagnosticar o sistema, foi instalado o **Lynis**, uma ferramenta de auditoria que verifica vulnerabilidades de configuração e gera um relatório com ações recomendadas.

## 2. Onde está
* **Ambiente:** Máquina Virtual Ubuntu Linux (`CSE-LABVM`)
* **Componente afetado:** Configuração de Firewall do Sistema (`iptables` / `UFW`)

## 3. Como reproduzir
Siga os passos abaixo para identificar a falha de configuração no sistema:

1. **Instale a ferramenta de auditoria Lynis** no terminal do Ubuntu utilizando o repositório oficial:
   * Importe a chave do servidor de chaves CISOfy:
     ```bash
     sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 013baa07180c50a7101097ef9de922f1c2fde6c4
     ```
   * Adicione o repositório Lynis mantido pelo CISOfy:
     ```bash
     echo "deb https://packages.cisofy.com/community/lynis/deb/ stable main" | sudo tee /etc/apt/sources.list.d/cisofy-lynis.list
     ```
   * Atualize os pacotes e instale a ferramenta:
     ```bash
     sudo apt-get update
     sudo apt install lynis -y
     sudo apt-get upgrade -y
     sudo lynis update info
     ```

2. **Execute a auditoria completa:**
   ```bash
   sudo lynis audit system
   ```

3. **Verifique o alerta de firewall:** No final do relatório, leia as seções **WARNING** e **SUGGESTIONS** e observe a mensagem para pesquisar e corrigir o problema indicado (você pode usar o link oficial contido no próprio aviso como ponto de partida). No meu caso, o alerta exibido foi:
   > `Iptables module(s) loaded, but no rules active [FIRE-4512]` *(indicando que o módulo de firewall está carregado no kernel, mas sem políticas ativas).*
   
   *Leia também o resultado detalhado do Scan para anotar o valor inicial do **HARDENING INDEX**.*

4. **Confirme o status do firewall:** No terminal, execute o comando abaixo para comprovar que o serviço encontra-se inativo (`Status: inactive`):
   ```bash
   sudo ufw status
   ```

## 4. Qual o impacto
Sem uma política de firewall ativa para filtrar o tráfego de entrada, qualquer serviço iniciado acidentalmente ou ferramenta de teste rodando na máquina fica acessível para outros dispositivos na mesma rede. Um invasor na rede local pode enumerar portas abertas, explorar serviços vulneráveis e tentar acesso não autorizado diretamente ao servidor.

## 5. Como corrigir

1. **Aplique as regras de filtragem diretamente no `iptables`:**
   ```bash
   sudo iptables -A INPUT -i lo -j ACCEPT
   sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
   sudo iptables -A INPUT -p tcp --dport ssh -j ACCEPT
   sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
   sudo iptables -A INPUT -j DROP
   sudo iptables-save
   ```

   ### O que cada regra significa
   * `sudo iptables -A INPUT -i lo -j ACCEPT`: Libera o tráfego interno (interface de loopback `lo`). Isso permite que processos dentro da própria máquina se comuniquem entre si.
   * `sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT`: Permite a entrada de pacotes que fazem parte de conexões já iniciadas por você ou relacionadas a elas (como a resposta de um site que você acessou ou de uma atualização de sistema).
   * `sudo iptables -A INPUT -p tcp --dport ssh -j ACCEPT`: Abre a porta do protocolo SSH (porta 22) via TCP para permitir que você acesse o servidor remotamente.
   * `sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT`: Abre a porta 80 (TCP), usada para tráfego web comum (HTTP).
   * `sudo iptables -A INPUT -j DROP`: Funciona como um filtro final ("pega-tudo"). Qualquer tráfego de entrada que não tenha se encaixado nas regras anteriores será descartado silenciosamente.
   * `sudo iptables-save`: Exibe as regras atuais na tela (geralmente usado com redirecionamento para um arquivo para salvar a configuração após reiniciar).
   
   > **OBS:** Se precisar gerenciar as regras de forma simplificada, pesquise sobre o utilitário **Ubuntu UFW** (*Uncomplicated Firewall*).

2. **Libere apenas portas essenciais e habilite o serviço UFW:** Permitir explicitamente apenas os serviços necessários (como SSH) e ativar o firewall:
  
   sudo ufw allow ssh
   sudo ufw enable
   ```

3. **Valide a correção:** Execute `sudo ufw status verbose` para confirmar que o status está ativo e rode `sudo lynis audit system` novamente para verificar que o alerta `FIRE-4512` foi eliminado e o **Hardening Index** aumentou.






<img width="377" height="271" alt="hardening_index" src="https://github.com/user-attachments/assets/358dd074-71b9-4d56-b47e-4df956f16cd2" />

Imagem do Relatório - Hardening Index

<img width="386" height="272" alt="relatorio_warnings_suggestions" src="https://github.com/user-attachments/assets/e7f353b1-7a6c-4871-ae11-ffa84fa1f862" />

Parte do Warning e Suggestions no Relatório

<img width="349" height="268" alt="ativando_firewall" src="https://github.com/user-attachments/assets/a935f75b-3037-4485-bfae-ad4580e34fc1" />

Vendo que o Firewall estava desativado e ativando-o

<img width="353" height="271" alt="relatorio_corrigido" src="https://github.com/user-attachments/assets/aed156ed-7a97-4207-aa66-c51e56248f2b" />

Relatório após correções feitas
