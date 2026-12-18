## Índice de Relatórios
* [01 - Exposição de Arquivo Público no Google Drive](#README.md)
* [02 - Firewall do Sistema Desativado e Sem Regras (Lynis + UFW/iptables)](02-firewall-linux-lynis.md)
* [03 - Envio de Senhas sem Criptografia (Docker + Wireshark)](03-envio-senhas-sem-criptografia.md)


=========================================================================================================================================

  
  O exercício que escolhi para relatar do desafio de 30 dias de Cibersegurança do Turno Zero foi o de criar um arquivo txt e deixar aberto para todos os públicos de forma proposital. Foi feito o upload desse arquivo no google drive e qualquer pessoa poderia acessá-lo com o link, sem logar e sem senha nenhuma.
  
  Antes desse exercício eu acreditava que ao subir um arquivo ele automaticamente ficaria restrito somente para mim e para pessoas autorizadas acessá-lo, sem precisar configurar (sou leigo em praticamente tudo e nunca precisei usar essa ferramenta). No entanto, eu estava equivocado.
  
  Consegui abrir o arquivo numa aba anônima somente com o link copiado, fácil e sem nenhum impedimento. Não foi pedido nenhum login, nem foi pedido para me identificar para ver o conteúdo do arquivo seja por e-mail, nome de usuário ou algo parecido. Felizmente, não havia nenhuma informação importante e confidencial nesse arquivo. Se fosse um conteúdo sensível qualquer pessoa poderia alterá-lo, editá-lo, roubar as informações e até restringir ou modificar o acesso de quem o criou. Muitos ataques acontecem por falta de atenção e descuidos que poderiam ser evitados, pois vulnerabilidades assim, podem comprometer desde uma pessoa até uma grande rede de pessoas e de empresas, se for pensar num cenário micro para um macro. Um mero detalhe pode trazer grandes problemas e isso não acontece somente no drive, mas também nos softwares, com as portas, as redes. É necessário sempre priorizar a segurança de todo o nosso conteúdo online, sempre da melhor forma possível. Obviamente nem todo mundo possui o conhecimento necessário para criar uma “fortaleza digital” com criptografia e outros recursos, porém o básico é crucial e necessário.
  
  Agora sei que, ao subir um arquivo é necessário sempre conferir e configurar as restrições de quem pode acessá-lo. E que, esse é um dos deveres de um analista de cibersegurança: identificar a brecha, analisar e corrigi-la e também identificar ocorrências anormais e solucioná-las. 

<img width="1600" height="843" alt="print-01" src="https://github.com/user-attachments/assets/6ae3a636-f246-4fc8-973d-ff50271b92f6" />
<img width="1600" height="839" alt="print-02" src="https://github.com/user-attachments/assets/14297a14-dffa-4c25-9228-8e3b19ff084b" />


