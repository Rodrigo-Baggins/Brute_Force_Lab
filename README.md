# Simulação de ataque Brute force em Laboratório Controlado; FTP,WEB E SMB
Simulação de ataques de força bruta usando Kali Linux contra Metasploitable, em ambiente isolado no VirtualBox.

##
Este projeto apresenta 3 cenários de ataque de força bruta explorando vulnerabilidades nos protocolos FTP,HTTP(WEB) E SMB. Vulnerabilidades que colocam em risco a segurança dos dados.

## Ambiente do laboratório
Maquina Atacante
- Kali Linux. Versão 2026.3, IP:192.168.56.101


   Maquina Alvo
  - Metasploitable 2, IP:192.168.56.103

    Ambas as máquinas foram executadas no Oracle Virtual Box. Suas configurações de rede foram ajustadas para HOST-ONLY, assim isolando-as da internet. Em casos pontuais foi habilitado a rede NAT na maquina atacante para realizar testes de varredura de portas no servidor scanme.nmap.org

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
## Ataque 2: Força Bruta no Web
Aqui o ataque foi realizado num formulario Web o qual era acessado assim: 192.168.56.103/dvwa/login.php. Fiz a mesma premissa de ataque do anterior, usando a Wordlists que já possuia. Porém,utilizamos o DEVTOOLS para entender como o formulario fazia sua requisição.
<img width="1920" height="1040" alt="Verificando resultado da Request no Devtolols" src="https://github.com/user-attachments/assets/9dd85e1f-a71d-4628-a399-0c9022bacb16" />
Um novo bruteforce foi realizado, porém o comando para formulario Web é o seguinte: 
medusa -h 192.168.56.103 -U user.txt -P pass.txt -M http \
-m PAGE:'username=^USER^&password=^PASS^&Login=Login'\
-m 'FAIL=Login failed- t 6

O Resultado foi que a Medusa encontrou as credenciais
<img width="1920" height="1040" alt="Credenciais encontradas Web" src="https://github.com/user-attachments/assets/c5772043-abbd-45c9-adba-28625accc6f7" />

E enfim acessei o Formulario
<img width="1920" height="1040" alt="Acesso Desbloqueado" src="https://github.com/user-attachments/assets/3c8b1eba-3195-4433-916c-7a6393a36472" />

##Ataque 3: SMB

Para enumerar o SMB utilizei o comando : enum4linux -a 192.168.56.103 | tee enum4_output.txt. Esse comando além de enumerar, cria um arquivo txt que podemos acessar pelo comando: less enum4_output.txt
<img width="1920" height="1040" alt="Enumerando SMB" src="https://github.com/user-attachments/assets/29427894-c8cb-469b-a354-7e459b4090f1" />

Após a varredura, os usuarios foram enumerados
<img width="1920" height="1040" alt="Lista de usuario SMB" src="https://github.com/user-attachments/assets/48975cb8-99b9-4cf1-83b3-1edd8c5f68e9" />

Com as informações de usuarios e possiveis senhas, hora de usar a estratégia chamada Password Spraying, que consiste em utilizar poucas combinações de senhas em inumeros usúarios, visando encontrar a senha mais vulneravel e então acessa-lo. Para isso, criei novas WORDLISTs com os novos dados enumerados de usuário e então rodei o ataque.

Criação WORDLISTs
<img width="1920" height="1040" alt="Wordlist SMB" src="https://github.com/user-attachments/assets/fe90c235-1d3a-4997-9807-b4aa9e49b77a" />

O próximo  passo é o comando: medusa -h 192.168.56.103 -U smb_users.txt -P senhas_spray.txt -M smbnt -T2 -T 50
<img width="1920" height="1040" alt="Bruteforce SMB" src="https://github.com/user-attachments/assets/efd2e7e5-dd99-465a-a592-159b421b260b" />

O comando achou as credenciais,("usuário:msfadmin" e "senha: msfadmin")as quais foram testadas, e acessaram com sucesso o SMB, assim constantando vulnerabilidades de fato perigosas.
<img width="1920" height="1040" alt="SmbAcessado" src="https://github.com/user-attachments/assets/ed0be727-e8db-4cc8-94e7-ba85c0d72f02" />
