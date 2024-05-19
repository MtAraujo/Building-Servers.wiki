# Baixando a iso

Começaremos baixando a versão escolhida da iso para o servidor. A versão escolhida para este tutorial foi a Windows Server 2016.
Para isso entraremos nesse site [Iso windows server 2016](https://www.microsoft.com/pt-br/evalcenter/download-windows-server-2016) e baixaremos a iso.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/57699967-5205-47c9-9fdf-bd445aedca88)

# Baixando o VirtualBox

Em seguida faremos o download do [VirtualBox](https://www.virtualbox.org/wiki/Downloads) para utilizarmos a iso do windows server.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/a3cf7a9e-f394-4b11-9792-687cdba96e0d)

Só instalar ele de forma padrão que ele funciona perfeitamente!!!

# Hora criar a maquina virtual!

Depois de instalar o [VirtualBox](https://www.virtualbox.org/wiki/Downloads) abriremos ele e clicaremos em **new**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/56a29216-6dab-42a9-aee7-67a7654c142e)

Na Janela que abriu, você ira colocar um nome para a maquina virtual e selecionara a iso que você baixou do [Windows Server 2016](https://www.microsoft.com/pt-br/evalcenter/download-windows-server-2016).

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/399f780f-fa37-497a-b6e4-946812b03519)

Na mesma janela selecione você deve selecionar a edição desktop para ter o explorer na instalação

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4486ad5e-f8b4-4c0b-ac52-1f00b8e21b99)

Na proxima tela você escolhera o nome de usuario em uma senha para logar no windows. Depois de escolher é só clicar em **próximo**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/8ad077af-f41d-4955-a615-d3ee203fd9e3)

Nessa tela você escolhera a quantidade de memória ram e a quantidade de clocks do processador que a maquina virtual podera utilizar(ela não vai consumir tudo de uma vez, só estará liberado para a utilização se necessário), recomendo utilizar no minimo 2048mb(2 gigas) de ram e 2 cpus. Utilizarei **8 gigas** de ram e **4** cpus(pois minha maquina fisica permite).

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4b5785a5-3537-4405-ae50-b3cc74cf3fcc)

Na proxima tela você escolhera a quantidade de memoria em disco a maquiva virtual poderá utilizar, recomendo deixar o padrão que é **50 gigas.**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/daadfce3-2d30-44a4-a912-f8d9d4b0ed40)

**Agora é só finalizar e criar a maquina virtual.**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/f4a5f207-bc7d-42c4-b7ba-ee46b2d3a261)

# Utilizando a máquina virtual

A máquina virtual vai ser iniciada após o ultimo passo feito e o sistema operacional será instalado(só aguardar por enquanto).

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/bfce21ac-ee9b-4dfc-84e7-e3cd048786f4)

Após a instalação ser finalizada a máquina virtual sera reinicializada e depois iniciara nessa tela. 

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4da5deb2-3c78-434a-a591-6d72da70f539)

E a primeira coisa que você deve fazer após iniciar o windows server é procurar o menu de atualizações e atualizar seu windows server.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/38e00a23-5238-4921-8e1c-a01e86eff8ee)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/bc079566-de20-4b86-a037-57f5e057decd)

Após atualizar reinicie a máquina virtual e poderemos começar as configurações necessarias pra construir um windows server útil.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/8bad36ae-74bd-4a25-b28f-1633846db591)

# Configurando o servidor

Iniciaremos modificando o nome do servidor. Entre na tela de local server e lá vai ter a opção c**omputer name**, clicando nela conseguiremos modificar o nome.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/c445ebb4-01da-4028-93ce-281294ccf90e)

Após clicar em **computer name** essa tela será aberta, clique em **change** para mudar o nome do servidor.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/dd169bfa-84fa-4b0c-8049-083ff2943756)

Você pode escolher o nome que quiser, recomendamos uma padronização para melhor identificação dos servidores posteriormente.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/41730c39-1f16-4fef-9b61-3e7e4e7d1870)

## Configurando o IIS(web) e o FTP.

### Parte 1: Configurar o IIS (Servidor Web)

Na pagina inicial do server manager, clique em **Add roles and features**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/71d684d7-8c63-4e9d-a608-587f22dc92b4)

Uma tela será aberta, clique em **next** e vamos para a tela seguinte.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/11d7a884-a0f5-4b13-8d3a-9c801419084e)

Selecione **Role-based or feature-based installation** e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/c395e0ab-401b-4cee-9fce-3ef49b27b643)

Selecione o servidor onde o IIS será instalado e clique em **Next**. Utilizaremos o padrão que é o servidor que está sendo utilizado.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/d3b720c7-2831-42dd-8a9e-b4f3077ef5e0)

Na lista de funções, marque Web Server(IIS).

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/e7a648ee-d7bf-4d35-b9bd-be1e5af8a233)

O assistente pode solicitar a adição de recursos necessários para o IIS. Clique em **Add Features** e depois em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/c1593ab0-c7b4-479c-be17-d6b6baaa60c8)

Clique em **Next** nas proximas telas até chegar a opção de instalar.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/d5ac6ea3-70b4-4da2-8710-fb949fa0360e)

Clique em **install** e aguarde a instalação ser finalizada.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/607670a1-4340-4a4c-be6c-95814ae344ec)

Após finalizar a instalação, feche a tela e na tela inicial o serviço que foi instalado aparecerá lá.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/ea113ba4-33cd-47a5-a74b-3c3015eba2bd)








 
