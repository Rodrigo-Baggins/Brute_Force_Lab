# Simulação de ataque Brute force em Laboratório Controlado; FTP,WEB E SMB
Simulação de ataques de força bruta usando Kali Linux contra Metasploitable, em ambiente isolado no VirtualBox.

##
Este projeto apresenta 3 cenários de ataque de força bruta explorando vulnerabilidades nos protocolos FTP,HTTP(WEB) E SMB. Vulnerabilidades que colocam em risco a segurança dos dados.

## Ambiente do laboratório
Maquina Atacante
- Kali Linux. Versão 2026.3, IP:192.168.56.101


   Maquina Alvo
  - Metasploitable 2, IP:192.168.56.103

    Ambas as máquinas foram executadas no Oracle Virtual Box. Suas configurações de rede foram ajustadas para HOST-ONLY, assim isolando-as da interne. Em casos pontuais foi habilitado a rede NAT na maquina atacante para realizar testes de varredura de portas no servidor scanme.nmap.org

## Ataque 1: Força Bruta no FTP
Neste cenário, foi utilizada a ferramenta Medusa para descobrir as credenciais do serviço FTP da maquina alvo, a partir de WORDLISTs de usuário e senhas.
Meu primeiro passo foi descobrir o IP da maquina alvo atraves de uma varredura no nmap.<img width="1920" height="1040" alt="IP do alvo identificado" src="https://github.com/user-attachments/assets/f673530a-25f0-4fad-9a9b-e36e09d88a1c" />
O COMANDO UTILIZADO FOI: nmap -v 192.168.56.0/24. Poderia ter usado o -sN para aparecer apenas os Hosts ativos.

Feito isso, iniciei a enumeração das portas ativas do Alvo. Realizei uma varredura de portas utilizando: nmap -V 192.168.56.103. A varredura me mostrou diversos serviços com portas abertas, inclusive o próprio FTP. Criei 2 Wordlist com nomes de usuarios e senhas as quais normalmente vem por padrão.
<img width="1920" height="1040" alt="Criação de Wordlists" src="https://github.com/user-attachments/assets/0129a526-d537-4828-a2ca-0ddf3d0fbed6" />


Então trouxe a Medusa para jogo, utilizei o comando de varredura,: medusa -h 192.168.56.103 -U user.txt -P pass.txt -M ftp -T 6. Este comando realizou o Brute force que trouxe as crendenciais de Login.
<img width="1920" height="1040" alt="Encontrando as credenciais FTP" src="https://github.com/user-attachments/assets/b5e876ca-f254-4ab5-815b-d044414ea6db" />

Por fim, realizei o Login com as credenciais obtidas no FTP
<img width="1920" height="1040" alt="Acesso ao FTP server concluido" src="https://github.com/user-attachments/assets/feb11ddd-9c69-466e-8b47-cde77272bb30" />
## Ataque 2:
