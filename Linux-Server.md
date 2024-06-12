# Baixando a iso

Começaremos baixando a versão escolhida da iso para o servidor. A versão escolhida para este tutorial foi a Ubuntu Server 24.04 LTS.
Para isso entraremos nesse site [Ubuntu Server 24.04 LTS](https://ubuntu.com/download/server) e baixaremos a iso.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/cbf46ec4-1e38-4526-9f39-c474558da837)

# Baixando o VirtualBox

Em seguida faremos o download do [VirtualBox](https://www.virtualbox.org/wiki/Downloads) para utilizarmos a iso do ubuntu server.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/a3cf7a9e-f394-4b11-9792-687cdba96e0d)

Só instalar ele de forma padrão que ele funciona perfeitamente!!!

# Hora criar a maquina virtual!

Depois de instalar o [VirtualBox](https://www.virtualbox.org/wiki/Downloads) abriremos ele e clicaremos em **new**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/56a29216-6dab-42a9-aee7-67a7654c142e)

Na Janela que abriu, você ira colocar um nome para a maquina virtual e selecionara a iso que você baixou do [Ubuntu Server 24.04 LTS](https://ubuntu.com/download/server)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/37ed21d9-59b4-4abd-8b44-908ddab3a610)

Na proxima tela você escolhera o nome de usuario em uma senha para logar no ubuntu. Depois de escolher é só clicar em **próximo**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/28aa4ecc-ded4-4086-8e99-92aea1b61bac)

Nessa tela você escolhera a quantidade de memória ram e a quantidade de clocks do processador que a maquina virtual podera utilizar(ela não vai consumir tudo de uma vez, só estará liberado para a utilização se necessário), recomendo utilizar no minimo 2048mb(2 gigas) de ram e 2 cpus. Utilizarei **8 gigas** de ram e **4** cpus(pois minha maquina fisica permite).

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4b5785a5-3537-4405-ae50-b3cc74cf3fcc)

Na proxima tela você escolhera a quantidade de memoria em disco a maquiva virtual poderá utilizar, recomendo deixar o padrão que é **25 gigas.**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/0a143c8b-d30d-4bc2-9335-79171d15913c)

**Agora é só finalizar e criar a maquina virtual.**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/2560760b-4640-4fd2-b3a2-d1da7105c68c)

# Utilizando a máquina virtual

A máquina virtual vai ser iniciada após o ultimo passo feito e o sistema operacional será instalado. Escolha a lingua que o servidor utilizara(Escolhi inglês).

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b1084dde-ef00-4e9d-8533-53561fb31900)

Nesta proxima tela você escolherá o layout de teclado, recomendo procurar o abnt2 que é o layout brasileiro de teclado. Para isso você irá na primeira opção que é a **Layout** e procurara pelo **Portuguese (Brazil)** que seria o layout brasileiro. E depois é so ir em done e apertar **Enter** para continuar.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/0c9d53d7-f9c1-483e-a2ed-07662321025d)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/035b7738-dcf2-43b0-8eb4-1d3d7c0468c0)

Na proxima tela você escolhera a forma de instalação do servidor ubuntu, deixei a padrão que o sistema. Para seguir so ir em **done** e apertar **Enter**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/6e71f744-b928-4276-8a14-3d58f475dfa9)

Aqui você selecionara a interface de rede, deixei a padrão do sistema. Para seguir so ir em **done** e apertar **Enter**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/bd8f32d2-0300-4c65-a30e-c6e2356798d9)
 
Você pode pular essas duas proximas telas, não utilizaremos elas no nosso servidor. Para seguir so ir em **done** e apertar **Enter**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/84c768c0-0425-4f0c-85b2-f85c9f1d26cd)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/a1ec33c0-1402-43e6-b060-3c6d0d7bc15e)

Agora você escolhera a forma de armazenamento, recomendo deixar o padrão do sistema. Para seguir so ir em **done** e apertar **Enter**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/bdccddd3-4b4f-4411-aa0d-11bf3f5d89a8)

Nesta tela você vai ver o resumo da instalação do servidor, agora é so ir em **done**, apertar **Enter** e concluir a instalação.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/e7656aff-f802-48f1-8be5-a59b5a45ea60)

Na proxima tela você vai configurar o usuario root do sistema, coloque as informações do jeito que você preferir.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4ea2dff5-2727-4cb0-8c2d-fd3f5a799dab)

Pule a proxima tela do Ubuntu Pro e a tela de instalação do SSH pois faremos instalação manual do SSH em breve. 

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/7536729e-c832-4cb7-9c9e-a01ca871c841)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/5e661be0-e009-48f2-9e36-a7cff62bae2a)

Pule a proxima tela também pois não utilizaremos nada nesta tela.

Agora a instalação sera feita, só aguardar ela finalizar e quando ela for finalizada a opçao de reboot ficara disponivel.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/6a43d0ed-c5e9-44ac-828b-77ae3811e78f)

Quando Reboot Now aparece significara que a instalação foi finalizada com sucesso, agora é so selecionar a opção **Reboot Now** e clicar **Enter**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/bf11fbf6-2122-45a0-bee8-818d72195e7d)

Após reiniciar, será pedido o usuario e a senha que foram criados anteriormente(não se esqueça dele). Após logar com seu usario criado o servidor estará pronto para uso e iniciaremos a configuração de alguns serviços.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/ddee50db-8ba4-469b-b727-c4078b99e2d3)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/aa1415d3-7ca7-4dde-9f46-09d8c3ed6603)

# Configurando o servidor

## Instalando Utilitários

### Net-tools

Antes de começarmos a instalar os serviços do servidor, vamos instalar alguns utilitarios. Iniciaremos instalando o net-tools utilizando o comando **sudo apt install net-tools**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/53192572-ce09-48e0-905a-1db5d8128459)

### Inetutils-ping

Agora instalaremos o Inetutils-ping com o comando **sudo apt install inetutils-ping**, aperte **Y** quando for necessário e de **Enter**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/d337403d-646a-49ec-9c79-9b2a8bd1253c)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/1e22e37f-4075-4bec-b96a-e1e5c8a4525c)

### OpenSSH
 
Instalaremos o SSH com o seguinte comando **sudo apt install openssh-server**, aperte o **Y** e **Enter** para completar a instalação.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/e9c67315-baf6-4fbe-b26f-a90db58f37eb)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b72cdc3d-506a-48af-b964-bd78cd781d89)

Agora iremos editar um arquivo de configuração para que o SSH funcione perfeitamente. Utilizando o comando **nano /etc/ssh/sshd_config**
entraremos no arquivo que iremos editar

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/a3a6e028-c34d-4b88-8baf-94274b3525c4)

Vá na linha que está escrito **#Port 22** e retire o **#**. Pode deixar a porta padrão do SSH ou escolher uma porta de sua preferência. Vou usar a porta padrão do SSH. Utilize o **CTRL + O** para salvar e o **CTRL + X** para sair do arquivo.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4513048a-1dc3-421a-9072-aa63b32e97c1)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/259dca88-3aa8-45c2-ae1b-cdb05f1d3fdd)

Agora iremos reiniciar o serviço SSH com o seguinte comando **/etc/init.d/ssh restart**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/6c02fe5b-725f-44af-ba1f-65d87c9e3ed1)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/a6520b64-a39b-4ad9-a3f1-bf53617ac3ef)

Pronto o OpenSSH está instalado.

## Configurando o serviço Apache

Para instalar o Apache e sua documentação, vamos utilizar o seguinte comando: **sudo apt-get install apache2 apache2-doc**, depois de utilizar o comando a senha do usário root vai ser requisitada, só colocar a senha que você escolheu que o comando sera executado com exito.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/df376f4e-d201-4aba-9f2b-71869f0eee29)

Depois que começar a instalar o apache, vai aparecer uma opção de continuar ou não com a instalação digite **Y** e aperte **Enter** no console para confirmar e continuar a instalação.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/1aa6a65a-83e2-4cf0-90dc-9da450e2079e)

Após finalizar a instalação podemos verificar se a instalação foi concluida com sucesso digitando **sudo systemctl status apache2** no console.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/e1c76b32-6749-4138-9779-93c6964253ee)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/6567f15c-7d3e-4aee-8938-792c30224722)

Após utilizar o comando teremos esta tela que confirma que o apache foi instalado com sucesso. Após verificar o sucesso da instalação aperte *ctrl + c** para sair do comando.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/0d5a60ba-1e76-4d53-9259-aa56bd61b383)

## Instalando o serviço DNS

Iniciaremos instalando o servidor bind9 que será necessario para utilizar o DNS, para instalarmos ele digitaremos no console o seguinte comando **sudo apt-get install bind9 bind9utils**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/648ef458-a375-4153-9831-72483a210b57)

Aperte **Y** e **Enter** para continuar.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/ee3843a8-3dd7-4978-a88f-02a06c16f759)

Agora iremos configurar os arquivos do bind9. Comece entrando na pasta do bind com o comando **sudo cd /etc/bind**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/9addb727-4889-4f18-8e74-2fa644bd874d)

Agora iremos editar o primeiro arquivo de configuração, utilizando o comando **sudo nano named.conf.local** entraremos no arquivo e poderemos editar seu conteudo.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b655d343-2b6a-487e-badc-9e6bcfe96c92)

Para começar escreveremos no arquivo o seguinte texto
**zone "matheustavares.com" {

type master;

file "/etc/bind/db.matheustavares.com";

};**

Utilizei meu nome, então coloque o seu nome no lugar de **matheustavares**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/ba2eb76a-a24b-4d53-8b58-7eed79435d2d)

Agora iremos fazer a zona reversa, primeiro salve o arquivo com o **CTRL + X** e depois **Y** e escreva o comando ifconfig no terminal para ver o ip do servidor porque vamos precisar dele para a proxima etapa.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/c28ddf2c-1344-4561-885b-932e0c82205f)

Onde tem escrito **inet** é onde iremos retirar o ip. Utilizaremos o primeiro ip, meu ip é **192.168.0.3** mas so utilizaremos o **192.168.0** e iremos utilizar ele ao contrario então sera **0.168.192**. Agora que sabemos o ip voltaremos ao arquivo que estavamos configurando anteriormente com o comando **sudo nano named.conf.local** e inseriremos no arquivo o seguinte texto

**zone "0.168.192.in-addr.arpa" {

type master;

file "/etc/bind/db.0.168.192.in-addr.arpa";

};**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/3d473cd5-0268-4cab-98f5-e1c727b0c21c)


Depois de inserir o texto no arquivo salve o mesmo com o **CTRL + X**. Agora iremos configurar o proximo arquivo, entre no arquivo com o seguinte comando **sudo nano /etc/bind/named.conf.options**
 
![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/0ccfe59c-0535-464d-a90e-d25e4875d2fd)

Retire os comentarios que é a barra dupla(//) do seguinte texto 

forwarders {

0.0.0.0;

};

E insira um DNS real no lugar do **0.0.0.0**, alguns exemplos de DNS reais são o **8.8.8.8** e o **1.1.1.1** utilizarei o segundo neste tutorial. Salve com o **CTRL + X** e depois **Y**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/880d7cdf-260e-40a8-af7d-f5c206972e6a)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/9f995b1a-165e-47d6-822e-ca188909c1e2)

Para facilitar a configuração do proximo arquivo, copie um arquivo pronto para o arquivo que você criou anteriormente. Faremos isso com o seguinte comando **cp db.local db.matheustavares.com**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/3db6188d-e701-4424-9b7b-60004e658c74)

Agora entre no arquivo que você fez anteriormente com seu nome o **db.matheustavares.com** é o que eu criei. Entraremos no arquivo com o comando **nano /etc/bind/db.seunome.com**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/8e8c939d-4a52-4bee-8a1f-b46909d8d9d5)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/c0b850e6-6aa4-4023-8c14-be6857b453c3)

Agora iremos editar o arquivo com o seguinte texto

$TTL 604800 ;

@ IN SOA servidor.matheustavares.com. root.matheustavares.com.(

 2; Serial

 604800 ; Refresh

 86400 ; Retry

 2419200 ; Expire

 604800 ) ; Negative Cache TTL

;

@ IN NS servidor.matheustavares.com.

servidor IN A 192.168.0.3

www. IN A 192.168.0.3

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4c830084-05f9-428f-befe-6d9206673da8)

Troque o nome do servidor(matheustavares) e o ip da maquina (192.168.0.3) pelo seu próprio. Salve o arquivo com o **CTRL + X** e **Y**.

Agora copie o proximo arquivo pronto para o arquivo da zona reversa com o comando **cp /etc/bind/db.0 /etc/bind/db.0.168.192.in-addr.arpa** e entre no arquivo da zona reversa com o comando **nano /etc/bind/db.0.168.192.in-addr.arpa**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/0457102b-e267-4bb1-82eb-c1833e5a29aa)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/296b2b7f-6905-4270-adb4-8fe163d50019)

O arquivo da zona reversa deverá estar com este seguinte texto

$TTL 604800 ;

@ IN SOA servidor.matheustavares.com. root.matheustavares.com.(

 2; Serial

 604800 ; Refresh

 86400 ; Retry

 2419200 ; Expire

 604800 ) ; Negative Cache TTL

;

@ IN NS servidor.matheustavares.com.

03 IN PTR servidor.matheustavares.com.

03 IN PTR www

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/dc25efb7-d55c-4eec-ab8e-1ca37dc1c13a)

Salve o arquivo com o **CTRL + X** e **Y**. Reinicie o serviço com o comando **sudo /etc/init.d/named restart**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/0bc47892-055d-485d-8ee4-29c59102d5f8)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/875f7a0d-9404-4079-b259-b325fa112a1c)

Utilize o comando **sudo /etc/init.d/named status** para verificar o status do servidor.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/ce693486-d82a-4419-9bb4-fe660a742c7c)

Agora entre no arquivo **resolv.conf** com o comando **sudo nano /etc/resolv.conf**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/ea081c01-5e01-42c4-9b0b-143979e922ce)

Apague as duas linhas abaixo de **nameserver** e coloque o ip da maquina(192.168.0.3) no lugar do ip que esta escrito em nameserver e salve com o **CTRL + X** e **Y**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/2b1e5337-dbd3-4b9e-920c-151f95be7690)

Agora entre no arquivo **hosts** com o comando **sudo nano /etc/hosts**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/c483761c-6a74-489d-93ca-ed190b1ac5f2)

Abaixo do segundo ip, coloque o ip da maquina(192.168.0.3) e o endereço do servidor(www.matheustavares.com) e salve com o **CTRL + X** e **Y**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/f6b8c2e6-616b-439f-a2b0-61e6da762ff4)

Para verificar se funcionou, instale o links com o seguinte comando **sudo apt install links**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/21196664-a9fe-408c-85bd-8d95a0782e90)

Agora escreva **links** no terminal e aperte **esc** para aparecer o menu.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/335f418d-eb92-41b9-a365-a8295030f5f8)

Agora aperte enter em **file** e depois em **go to url** e coloque o url(www.matheustavares.com) que você editou nos arquivos anteriores.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/f9c3e44a-fddc-48a2-ab8a-2d60ee0081e8)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/d0f60917-cf3e-4b22-848f-1ef8ec44556e)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/22691afb-5dc9-498c-935c-ce34d7157d2d)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/40b0fac0-3c0f-4a13-8472-57452cad1081)

## Instalando o Servidor FTP

Começaremos instalando o ProFTPd com o seguinte comando **sudo apt-get install proftpd**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/9c9851a7-3eaf-4009-9741-b063c624947c)

Entre no arquivo de configuração do **proftpd** com o seguinte comando **sudo nano /etc/proftpd/proftpd.conf**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/016b12f1-fb89-4044-ac45-12b315a69f8d)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/e6c42e89-7af2-46e1-9298-4cf4cf0e0a5e)

Dentro do arquivo você vai alterar as seguintes linhas: em ServerName "**Coloque seu nome aq**" você vai colocar seu nome no lugar de Debia, Retire o comentario da linha DefaultRoot ~ e em **MaxInstances** altere de 30 para 5(talvez você tenha que procurar mais abaixo no arquivo para achar cada linha).

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/1f8f46d4-ceda-4154-9670-3d08c5e809ea)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/1006a4fd-e156-477c-b201-6c882777cccf)

Se você quiser limitar a taxa de tranferência do servidor você pode colocar o seguinte texto no final do arquivo: **TransferRate RETR 8:10**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/443666f5-0cc0-4da9-bd78-e30fc38334fc)

Altere a linha **ShowSymlinks** para off. 

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/befb2c3a-5963-4563-8890-213abe5ddb52)

Retire o comentario da linha **RequireValidShell**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/d3d5fc87-4a46-4d0d-99fb-dbcbe3c6e89d)

Adicione no **RootLogin off** final do arquivo. 

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/8353b52f-c673-4abb-932f-93dcdf38417e)

Retire o comentário de toda a tag **<Anonymous ~ftp>**. Salve e feche o arquivo.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/eb410698-8d23-46a6-9e50-6286cd3e5e7b)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/faeedba8-3006-48f7-8656-b6f799c0ce8e)

Reinicie o serviço com o comando **/etc/init.d/proftpd restart**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/7f52316b-b3e6-41ac-884e-32bca05e251a)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/918f1b34-5040-4c8e-a8ed-c0f8167ddbe6)

Use o comando status para verificar se o serviço está funcionando **/etc/init.d/proftpd status**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b6b6a1d5-6243-44ae-9518-6a91d982c447)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/de826d7c-77bf-432e-9f2b-f3d8f4f24b4f)

Crie um usuario ftp agora, utilizando o comando **sudo adduser usuarioftp1** você pode mudar o nome do usuario(usuarioftp1) para o que você quiser, coloque uma senha para o usuario, repita a senha e dê um nome para esse usuario ser facilmente reconhecido.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/42df195c-c404-428c-9e8a-a39c78265f08)

Por segurança é recomendado criar uma pasta separada para o usuário, para isso utilizaremos o comando **sudo mkdir /home/usuarioftp1/ftp** para criar a pasta. 

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/5547a0c9-3516-47e5-b0c1-d15caec9fc00)

Agora iremos alterar uma configuração para impedir que o usuarioftp1 utilize outros locais no sistema, primeiro entraremos no arquivo passwd com o comando **sudo nano /etc/passwd**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/fcd2b540-1b9d-419f-88f1-f78df3114839)

Iremos na linha do usuarioftp1 que será a ultima ja que você acabou de criar o usuario. Você vai alterar a linha para **usuarioftp1:x:1001:1001:ftp user 1,,,,:/home/usuarioftp1/ftp:bin/nologin**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b4fce83e-d698-4cf4-927c-0ce1066695de)

Utilize os comandos em sequencia agora, para retirar a propriedade da pasta do usuarioftp1 do root do sistema, primeiro entre na pasta do usuario com o comando **cd /home/usuarioftp1** e depois utilize o comando **chow usuarioftp1:usuarioftp1 ftp** e utilize o comando **chmod 770 ftp** para que só o usuarioftp1 tenha acesso a pasta

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/1eab93d7-911a-4849-9817-7e3793506838)

Agora iremos verificar se o servidor FTP está funcionando, irei entrar no explorer da minha maquina fisica e testar. Coloque **ftp://192.168.0.3** na barra de tarefas e verifique se está funcionando o modo anonimo.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/7b04d7f4-fb92-4b1e-bb88-a8ad1ac9e035)

Está funcionando, agora iremos verificar se o usuario que foi criado está funcionando. Clique com o botão direito no explorer dentro da pasta do ftp. Clique em mostrar mais opçoes e depois clique em logar como. Coloque o login do usuario e a senha que foram cirados anteriormente.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/3b41f97f-46d2-49f2-8e24-4b0e003cf544)

Verificamos que o servidor FTP está funcionando e que o usuário também esta funcionando.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/233778ba-854c-4fd3-a485-e0cc865565b6)

## Configurando o SAMBA

Vamos começar instalando o pacote do samba utilizando o seguinte comando no terminal **sudo apt-get install samba samba-common** e aperte **Y** para continuar.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/07b901e4-d546-4ba7-85c8-8bd9b0e8552c)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/2cd95882-6931-4bda-a8ee-861b37b2d212)´

Agora iremos configurar o samba, para isso entraremos no arquivo de configuração com o seguinte comando **sudo nano /etc/samba/smb.conf**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/1d0d2862-a3be-4ed3-b975-2c88dc4428f3)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/8bd7b44f-9696-468a-b661-3e01b2bb87ab)

Procure **usershare allow guests = yes** e apague tudo que tiver após ele, adicione **netbios name = ifma_matheustavares** e **security = user** na tag global(que fica no inicio do arquivo), mude o workgroup para **ifma_matheustavares** e server string para **Servidor dos Matheus**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/f3107d15-8405-49af-9af9-508f1285a95d)

Onde tiver **matheustavares** ou **Matheus** insira seu nome. Em seguida insira este texto no final do arquivo

[printers]

comment = Compartilhando as Impressoras

browseable = no

path = /var/tmp

print ok = yes

guest ok = yes

read only = yes 

create mask = 0700

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/a2abacac-5038-4757-b445-d82d735f2795)

Em seguida insira este texto no final do arquivo.

[public]

path = /home/samba

guest ok = yes

browseable = yes

writeable = yes

printable = no

create mask = 0777

force create mode = 0777

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/aa8b2003-f187-48b3-8b4f-b3db7bd3cd60)

Salve o arquivo com o **CTRL + X** e **Y** e vá em home com o comando **cd /home**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/aa3b1816-d3a7-437e-9c75-24cc88fcd537)

Crie a pasta samba no diretório com o comando **mkdir samba**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/174a461a-09af-4a11-b604-e1a0966c2901)

Dê todas as permissões para o diretório com o comando **chmod 777 samba** e depois volte para o arquivo de configuração do samba com os seguintes comandos **cd /etc/samba** e depois **nano smb.conf**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/a39c0a16-2c3d-4e88-b2f0-5f6de628425c)

Agora insira este texto no arquivo.

[homes]

Comment = Diretórios dos usuários registrados.

path = /home/%U

valid users = %U

hosts allow = 192.168.0.3, 192.168.1.10

read only = Yes

create mask = 0700

directory mask = 0700

browseable = No

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/a8e6c881-cf6f-4d18-af17-cf65a67aa696)

E por fim insira o seguinte texto 

[alunosifma]
Comment = Diretórios dos alunos
path = /var/samba/alunosifma
valid users = matheus, lailla
create mask = 0777
force create mode = 0777
guest ok = yes

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/a566c071-3620-46d5-9653-0da866d10947)

Salve com o **CTRL + X** e **Y** e vá no diretório **var** e crie o diretório **samba** com o seguinte comando **cd /var** e depois **mkdir samba** para criar o diretório dos alunos **cd /samba** e crie o diretorio com o comando **mkdir alunos** e depois dê permissão para o diretório alunos com o comando **chmod 777 alunos**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/2de6da0a-cf50-421e-857b-f1c71323d970)

Aplique a recursividade no diretório samba seguindo esses passos, primeiro saia do diretório com o comando **cd ..** e depois de a permissão com o comando **chmod -R 777 samba**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b7412466-1005-4ce9-9886-489d2eb6dc0e)

Agora reinicie o SAMBA com o comando **/etc/init.d/smbd restart** e verifique se o serviço está funcionando com o comando **/etc/init.d/smbd status**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/1081bdb3-d731-40fb-943e-f6b5510309df)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/16f28b27-fe09-4522-83f8-5b3a7157ad61)

### Testando o SAMBA

Para testar o SAMBA aperte **windows + R** na sua máquina windows e digite **\\192.168.0.3\** na janela que foi aberta(digite seu ip no lugar de 192.168.0.3).

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/309adaf2-f229-4eff-8982-858c7ef00ade)

Esta tela de login vai ser aberta, coloque seu login e senha do servidor que você decidiu no inicio deste tutorial.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/dacd07c7-1c46-4ce8-b84f-19e0cee514ca)

Agora você vai ver esta tela e confirmar que o SAMBA está funcionando.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/58f3b257-2d61-4be9-99ec-c322c35de2aa)

## Configurando o Servidor DHCP

Para iniciar vamos configurar outra placa de rede que iremos utilizar para o Servidor DHCP, para isso desligue a máquina virtual, vá no virtualbox, clique nas configurações da máquina virtual e vá em **Network** e depois clique em **Adapter 2** e clique em **Enable Network Adapter** para ativar a placa de rede nova.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/52911431-6ada-4d45-89f3-5e879bdb4c97)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4974caea-1a39-49cb-9366-c671a78aa974)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/26debbf3-6498-4485-a556-290fff020a74)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/07593a22-7525-4b40-aa62-fd7560ed85a6)

Em **Attached to:** escolha a NAT que vai ser a placa de rede que vamos utilizar e por fim clique em ok e inicie a máquina virtual.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/9b895331-7a49-47c3-a7f3-6796201c9395)

Procure agora a nova placa de rede, com o comando **lshw > hw.exe** e depois **nano hw.exe** você vai ter um arquivo onde tem todo o 'hardware' da maquina virtual, procurando nele você vai achar a placa de rede nova para pegar o nome dela para podermos ativa-la.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/854a430e-82d0-49aa-b5fe-1ab362c150f4)

Apertando **CTRL + W** você pode buscar algo específico no arquivo, então iremos pesquisar **ETHERNET** para procurar as placas de rede da maquina.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/7b4a50b4-3879-4e4f-adc9-9ca238f2df4b)

Essa que foi achada é a placa de rede que ja estavamos utilizando, so olhar o logical name **enp0s3** e veremos que ja utilizamos ela anteriormente, continue procurando. Descendo um pouco no arquivo encontramos uma placa de rede que não aparece no ifconfig, pegaremos o logical name dela **enp0s8** e ativaremos ela com o seguinte comando **ifconfig enp0s8 up**, pronto a placa de rede nova está ativa e aparecera no ifconfig.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/46602385-10cd-4ccd-b406-d09736b98542)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/31119927-d896-41b4-9bb5-03b62cf4af8c)

Agora iremos configurar um endereço de ip fixo para essa nova placa de rede com o seguinte comando **ifconfig enp0s8 10.0.0.10 netmask 255.255.255.0**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/6aae1dc1-662f-43e8-9a15-1d8613dcd4aa)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/af2ce082-c61e-47d6-9827-f2fb1eedc95a)

Agora instale o DHCP com o comando **sudo apt-get install isc-dhcp-server**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/2073e1c9-75ef-486b-bf31-593611044a91)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/132533f6-2e40-4493-b6a8-415120640eb9)

Agora entraremos no primeiro arquivo de configuração com o comando **sudo nano /etc/default/isc-dhcp-server**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b49cd71d-7ceb-441d-981a-d875bc3e2f97)

Retire o comentário da terceira linha que é a **DHCPDv4_CONF=/etc/dhcp/dhcpd.conf**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4f7b1ab0-6908-4457-9843-0da08b9aab64)

Agora coloque o nome da placa de rede **enp0s8** na linha **INTERFACESv4=""** e comente a linha **INTERFACESv6=""** pois não vamos utiliza-la. Salve o arquivo e saia.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/6db0a58e-941f-427e-99d0-92591c8daba0)

Agora entraremos em outro arquivo de configuração com o seguinte comando **sudo nano /etc/dhcp/dhcpd.conf**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/43f6c2dc-cf07-43e1-a24a-049b87d82203)

Edite os seguintes pontos:

option domain-name "matheustavares.com";

option domain-name-servers 1.1.1.1, 9.9.9.9;

default-lease-time 86400;

max-lease-time 172800;

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/7f2890a0-27ad-403c-ba06-b7ba7a53a047)

Retire o comentário da linha **authoritative**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/2fb493fc-6f91-4f4b-9e9f-044d7bce48af)

Retire o comentário do trecho da imagem abaixo.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/d5c1938e-5abc-4a71-b887-32eaf6184dcc)

E edite o trecho como a imagem abaixo.

subnet 10.0.0.0 netmask 255.255.255.0 {
  
  range 10.0.0.50 10.0.0.200;

  option domain-name-servers 1.1.1.1, 9.9.9.9;

  option domain-name "matheustavares.com";

  #option subnet-mask 255.255.255.224;
  
  option routers 10.0.0.10;

  option broadcast-address 10.0.0.255;

  default-lease-time 86400;

  max-lease-time 172800;

}

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/647a0080-2bc7-46b8-9d55-291902d856a6)

Para deixar reservado o ip da impressora é só retirar o comentário do trecho da imagem abaixo.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/37e8465c-9a87-42de-a217-2304a51e8da3)

E editar com as informações da sua impressora:

hardware ethernet é o endereço MAC da sua impressora e o fixed-address é o ip dela(o ip da impressora tem que estar no range colocado anteriormente, o meu é do ip 10.0.0.50 ao ip 10.0.0.200 e o escolhido para a impressora foi o 10.0.0.99 dentro da range). Salve e saia do arquivo.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/656f1fb2-6fbb-4244-94f2-c184091a8556)

Reinicie o servidor com o comando **/etc/init.d/isc-dhcp-server restart** e verifique se ele está funcionando com o comando **/etc/init.d/isc-dhcp-server status**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b047f228-e7d4-4caf-a2a5-75c7c4999063)

## Instalando o SQUID

Primeiro instalaremos os pacotes do squid com o seguinte comando **sudo apt install squid**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/1ba55bf2-aa3f-43d0-baa7-7629098bd1fb)

Faça um backup do arquivo de configuração utilizando o comando **cp /etc/squid/squid.conf /etc/squid/squid.conf.backup** e depois apague todo o conteudo do arquivo de configuração com o comando **echo 0 > /etc/squid/squid.conf**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/40e87ba1-99e7-4aee-9b8e-254fd26eee7b)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/f317a6a5-20a5-4fc8-8f4b-3980de41d9d6)

Agora entre no arquivo de configuração com o comando **sudo nano /etc/squid/squid.conf** e apague o 0 que tem nele.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/5647dca5-cffc-4e77-a5c3-893d8430a076)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/ed9d31e7-7ab2-4986-8dc3-57ee65c3e0f5)

Insira o texto a seguir no arquivo, salve o arquivo e saia dele.

http_port 3128

error_directory /usr/share/squid/errors/Portuguese

cache_mem 1024 MB

cache_mrg MatheusTavares

#Importante.. ela define os arquivos e diretótios aonde ficarão a cache
cache_dir ufs /var/spool/squid 10000 16 256

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/28a09539-e240-4696-b97e-82a7a506c69d)

Agora iremos criar o diretorio para os arquivos cache com o comando **mkdir -p /var/spool/squid** e vamos configurar as permissões do diretório com o comando **chown www-data:www-data /var/spool/squid**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/051719b6-f4ef-4e2e-befc-286ddce5f5dc)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/9666c25e-b872-4bc2-b6d2-723030336a35)

Agora volte ao arquivo de configuração do squid com o comando **sudo nano /etc/squid/squid.conf** e insira o seguinte texto

maximum_object_size_in_memory 64 KB
maximum_object_size 512 MB

cache_swap_low 70
cache_swap_high 95

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/41b3f9a3-9337-4e63-886b-6101d239ef49)

Agora insira as linha de configuração dos logs

#Log dos acessos

access_log daemon:/var/log/squid/access.log squid

#Log da Cache (arquivos)

cache_log /var/log/squid/cache.log

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/358d6fd8-8d9d-4231-a09b-e9ba00cfc14d)

Agora iremos inserir as regras de rede

#Regras da Rede

acl localnet src 192.168.1.0/24

#http

acl Safe_ports port 80 

#ftp

acl Safe_ports port 21 

#https

acl Safe_ports port 443

acl CONNECT method CONNECT

http_access deny !Safe_ports

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/553a43f4-21ab-4e5a-a45a-426fa9446138)

Agora iremos inserir as configurações de sites proibidos com a seguinte configuração, insira ela no arquivo de configuração. Salve o arquivo e saia.

acl sitesproibidos url_regex -i "/etc/squid/sitesproibidos"

http_access deny localnet sitesproibidos

http_access allow localnet

http_access allow all

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/8ef8058b-7ac0-4eba-8354-668af133e00c)

Agora iremos criar o arquivo com os sites proibidos com esse comando **sudo nano /etc/squid/sitesproibidos**. Após criar o arquivo insira palavras relacionadas aos sites que você quer proibir o acesso no servidor linux. Se quiser usar uma lista você pode pegar neste link [Lista de sites para bloquear GIT](https://github.com/blocklistproject/Lists).

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/f771a2e6-7bb4-4ee0-9e3b-d2a2d5db5dfe)

Utilizei uma lista genérica para bloquear em um possivel servidor empresarial. Teste se o squid foi configurado corretamente com o comando ****

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/dd9b862c-b408-47a2-9120-8bf164f6e7c0)

Agora iremos compartilhar a internet entra as placas de rede e mandar para o SQUID. Primeiro utilize esse comando **echo 1 > /proc/sys/net/ipv4/ip_forward** depois use o comando **iptables -t nat -A POSTROUTING -o enp0s3 -s 192.168.0.3 -j MASQUERADE**(troque o ip **192.168.0.3** e a interface de rede **enp0s3** por informações da sua máquina) agora enviaremos para o SQUID com o comando **iptables -t nat -A PREROUTING -p tcp --dport 80 -j
REDIRECT --to-port 3128**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/131b2722-6128-4c7c-a764-1014d1f5b8eb)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/ef669dcd-c199-42dd-892a-72f801479a9b)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/99ab2ce4-794c-4cae-9874-3c5c89d0f54a)

Pare o serviço do SQUID com o comando **/etc/init.d/squid stop**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/1e157b33-f32d-45e0-9ac9-29dbd90609bb)

Mate o serviço do SQUID com o comando **squid -k shutdown**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/e9499d60-aca8-45ba-b0c8-ac1481d36f49)

Vá no diretório spool com o comando **cd /var/spool** e dê permissão para o diretório squid com o comando **chmod 777 -R squid**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/aa104a5f-4363-4e02-81c8-c99d9a65a3b9)

E utilize o comando **squid -z** para criar o cache

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/35113f7e-79f0-46bb-8c72-a2d2290f020d)

Agora inicie o serviço do squid com o comando **/etc/init.d/squid start** e verifique se ele está funcionando com o **/etc/init.d/squid status**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/53a5bc5d-3eb1-4880-9c3e-bad975dca952)

Pronto o SQUID foi instalado com sucesso!

## Conteúdo Bônus: IPSEC

Para utilizarmos o IPSEC precisaremos de outra maquina virtual, para isso feche a máquina virtual e clique com o botão direito na máquina virtual que estavamos utilizando até agora no virtual box e clone ela.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/5ab0ff6b-38a1-486e-ad1a-b6e0ba0461d2)

Agora temos duas máquinas virtuais e poderemos utilizar o IPSEC. Abra as duas e vamos iniciar configurando a máquina virtual original. Comece instalando o stronsgwan com o comando **sudo apt install strongswan**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/a85a7547-1610-4eb7-86df-1a6e1cb0f62a)

Crie um backup das configurações do IPSEC com o comando **cd  /etc** e **cp /ipsec.conf cp /etc/ipsec.conf.backup**. Agora entre no arquivo de configuração com o comando **sudo nano ipsec.conf**, apague tudo no arquivo e insira o seguinte texto

config setup

        charondebug="all"

        strictcrlpolicy=yes

        uniqueids = no

conn %default

conn Servidor01para02

        authby=secret

        auto=route

        keyexchange=ike

        left=192.168.0.3 (Coloque o ip da máquina original aqui)

        right=192.168.0.8 (Coloque o ip da máquina clone aqui "use o ifconfig no clone para saber o ip")

        type=transport

        esp=aes256-sha2_256!

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/2c587786-52d5-4877-8d49-da35d0807403)

Salve e saia do arquivo. Agora configuraremos o arquivo de senha, entre nele com o comando **sudo nano /etc/ipsec.secrets**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b3b842f8-3a0f-4554-8a36-a6cd3b9340a4)

Insira o texto no arquivo

192.168.0.3(ip da máquina original) 192.168.0.8(ip da máquina clone) : PSK "insira a senha de sua preferência aqui"

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/c8bb99d0-b48e-4a7d-93b8-33017e9a3d69)

Agora reinicie o IPSEC com o comando **ipsec restart** e use o comando **ipsec status** para verificar se ele está funcionando.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/ca9e4c9a-65c2-4903-9783-c6100420deb1)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/08a330ed-de5d-4fbc-83ed-1159cf262008)

Agora iremos para a máquina clone seguindo os mesmos passos e modificando apenas as configurações específicas de cada máquina. 

1 - Instale o strongswan.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/26bfcc19-11ad-46bf-b654-fc959825b90a)

2 - Faça o backup do arquivo de configuração e depois edite ele.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/504bc330-bdb9-4665-8746-86a97cfd07b8)

3 - Insira o seguinte texto no arquivo.

config setup

   charondebug="all"

   strictcrlpolicy=yes

   uniqueids = no

conn %default
conn Servidor02para01

   authby=secret

   auto=route

   keyexchange=ike

   left=192.168.0.8(ip da máquina clone)

   right=192.168.0.3(ip da máquina original)

   type=transport

     esp=aes256-sha2_256!

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/adce6747-587a-4c72-b309-eb81b16fdd9a)

4 - Salve e saia.

5 - Agora entre no arquivo de senha

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/dc612498-db67-411a-9615-289e2dc392d4)

6 - Coloque o seguinte texto

192.168.0.8 192.168.0.3 : PSK "insira a senha de sua preferência aqui"

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/7b7f7d51-0530-4216-9212-f4566e27988b)

7 - Reinicie o IPSEC

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/a0d1f763-090d-48df-87fa-31da204aa2db)

8 - Verifique o status

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/a28fd995-f455-410e-887b-380a1f9cf245)

### Testando o IPSEC com as duas máquinas

Utilize o comando **ping -s 4048 192.168.0.8** na máquina original para verificar se o IPSEC está funcionando.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/5795877d-ba44-4c14-b437-d7161bf8694b)

Está funcionando





