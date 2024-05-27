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

### Configurar o IIS (Servidor Web) e instalando o FTP

Na pagina inicial do server manager, clique em **Add roles and features**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/71d684d7-8c63-4e9d-a608-587f22dc92b4)

Uma tela será aberta, clique em **next** e vamos para a tela seguinte.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/11d7a884-a0f5-4b13-8d3a-9c801419084e)

Selecione **Role-based or feature-based installation** e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/c395e0ab-401b-4cee-9fce-3ef49b27b643)

Selecione o servidor onde o IIS será instalado e clique em **Next**. Utilizaremos o padrão que é o servidor que está sendo utilizado.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/d3b720c7-2831-42dd-8a9e-b4f3077ef5e0)

Na lista de funções, marque Web Server(IIS) e FTP Server, expanda o FTP Server e selecione também o FTP Extensibility.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/3970c252-aa76-48bb-86cc-86d9a1e76cfc)

O assistente pode solicitar a adição de recursos necessários para o IIS. Clique em **Add Features** e depois em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/c1593ab0-c7b4-479c-be17-d6b6baaa60c8)

Clique em **Next** nas proximas telas até chegar a opção de instalar.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/d5ac6ea3-70b4-4da2-8710-fb949fa0360e)

Clique em **install** e aguarde a instalação ser finalizada.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/607670a1-4340-4a4c-be6c-95814ae344ec)
![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/61b41b86-d680-4a6b-9690-ceb38a08dbfd)

Para testar se o servidor IIS está funcionando, digite o ip **127.0.0.1** no navegador para testa(O ip deve carregar como a imagem a seguir).

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/15792b75-b998-477b-a490-7996eb78fb39)

Após finalizar a instalação, feche a tela e na tela inicial o serviço que foi instalado aparecerá lá.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/ea113ba4-33cd-47a5-a74b-3c3015eba2bd)

### Configurar um Site Web
Escreva IIS na barra de pesquisa do windows e abra o Gerenciador do Internet Information Services (IIS).

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/53c1b00f-5da9-42bc-b1f8-a0b632d0eeb5)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/cf3e72b2-e7b7-465e-b1af-64e869c86364)

No lado esquerdo, clique no servidor e expanda as opções, na pasta chamada site, clique com o botão direito do mouse e clique em **ADD Website**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/6ca9a47e-ef34-48b7-ab66-79b8adb77b5c)

Insira um nome para o site e escolha a diretório para o site, foi criado no disco local, na pasta inetpub o diretório wwwroot que será onde os arquivos do site estão armazenados.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/9ac3e5fa-5356-4208-96c8-25acb913b201)

Como já tem um site padrão feito pelo próprio IIS, você pode usar ele ou excluir o site padrão para utilizar o novo na porta 80 que é a padrão, no canto direito do manager tem a Manage Website e la é onde você vai iniciar o site criado.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/1a23e5ff-6327-442f-ad25-5c060948bf9b)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/9b58a333-ba16-4ad4-b046-3707a070348e)

### Configurando o site FTP

No canto direito dentro do IIS Manager, tem a opção de criar um site FTP, clique nela.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/7da5c0eb-ea5a-44a0-9be0-ce52c11ab39b)

Escolha o nome para o site e o diretório, na mesma pasta do site anterior vai ter a pasta ftproot que é o diretório escolhido para o site ftp, em seguida clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/c82b7c01-9ac2-4860-9dec-5fd12f9b5df2)

Deixe o padrão na próxima tela modifique apenas na aba SSL, mude para No SSL, em seguida clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/7b58b3ff-8f7e-4a46-9e8d-03751f9ce53d)

Escolha a autenticação básica na próxima tela e coloque para todos os usuários terem permissão de leitura e escrita.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/d5d9b1d8-8eba-478d-93b2-485bb7ec9dfb)

Pronto você agora tem o **IIS** e o **FTP** configurados no seu servidor, em seguida configuraremos compartilhamento de arquivos no servidor.

## Configurando o compartilhamento de arquivos

Abra o Server Manager. Clique em **Manage** e selecione Add Roles and Features. No assistente, selecione Role-based or feature-based installation e clique em **Next**. Selecione o servidor e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/7f6abf5d-34e4-4a3c-92f2-453c2bdbaa85)

Na lista de funções, marque **File and Storage Services**. Expanda "Serviços de Arquivo e iSCSI" e marque **File Server**.
Clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/82c9deaf-7922-4735-b4ec-0342b77752b4)

Clique em **Add Features** quando solicitado e clique em **Próximo**. Clique em **Install** e aguarde a conclusão da instalação. Após a instalação, clique em **Close**.

No Server Manager, vá para **File and Storage Services**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b8aefa1a-ec12-4b26-8886-a9f8c60624e9)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/47cdc77d-6882-4c1a-9e03-df9394f7305f)

Na seção **File Servers**, selecione o servidor onde o compartilhamento será configurado. Clique com o botão direito no servidor e selecione **New Share**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/649ac533-63a1-4ca4-a3d6-c72f82d2a904)

No Assistente de Novo Compartilhamento, selecione o tipo de compartilhamento adequado:

* Compartilhamento SMB Rápido (SMB Share Quick): Configuração rápida para compartilhamento básico.
* Compartilhamento SMB Avançado (SMB Share Advanced): Configuração avançada com mais opções de controle.

Selecione a opção desejada e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/dcea1d08-4ad0-487b-864c-7d4162725211)

Escolha o caminho da pasta a ser compartilhada em Custom Path: Selecione **Type a custom path** e navegue até a pasta desejada ou crie uma nova pasta. Clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/e91dfe74-940e-410a-ba6a-05f6607614e1)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/bb83d66d-0cc6-4712-810f-044312a9c44b)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/0d5734ee-1c45-4214-8c2f-b12ef03dd188)

Insira um nome para o compartilhamento. O nome do compartilhamento será usado pelos usuários para acessar a pasta compartilhada. Clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4dd38aa6-04ef-4727-93cd-0bdb5a6e7754)

Configure as permissões de compartilhamento conforme necessário: Clique em **Customize Permissions** para definir permissões específicas para usuários e grupos. Clique em **Próximo**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/9a608312-b604-48bd-9d09-59dfcd9626a4)

Configure opções adicionais, como cotas de uso e criptografia, se necessário. Clique em **Next**.

Revise as configurações e clique em **Create**. Aguarde a conclusão da criação do compartilhamento e clique em **Close**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b8ef8c3d-6002-4362-87c4-6e3836b348e0)

### Configurarando Permissões de Segurança

Navegue até a pasta compartilhada no Explorador de Arquivos. Clique com o botão direito na pasta e selecione **Properties**. Vá para a aba **Segurança**. Clique em **Editar** para alterar as permissões.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/5cad64a2-bb1c-43bd-9ac4-08f2d0523f20)

Adicione os mesmos usuários ou grupos que você configurou nas permissões de compartilhamento. Configure as permissões NTFS (Leitura e Execução, Modificar, Controle Total) conforme necessário. Clique em **Aplicar** e depois em **OK**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/8c7a6455-79e8-4143-8e29-22332540f13c)


## Configurando impressoras

### Instalando configurações necessárias para utilizar impressora

Abra o Server Manager. Clique em **Manage** e selecione Add Roles and Features.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b1afe07a-be25-4be7-b036-427e71e5fcb4)

No assistente, selecione Role-based or feature-based installation e clique em **Next**. Selecione o servidor e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/7b45cba1-cc44-4dba-9655-b85765f83910)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/353c3bba-1cf5-4f43-a839-26e3b85080af)

Na lista de funções, marque Print and Document Services. Clique em **Next** e depois em **Instalar** para concluir a instalação, (Se pedir clique em Add Features).

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/627bec66-9790-42fa-8054-4af350b34fd2)

### Adicionando uma impressora nova

No Server Manager, vá para Tools e selecione **Print Management**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4bc5ae6d-1e2e-4fff-8f4c-1a01cc257a51)

No **Print Management**, expanda o nó do servidor e clique com o botão direito em **Printers**. Selecione **Add Printer**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/f30b7b9d-4246-491f-8e1a-e40fce2f09a4)

Selecione **Adicionar uma nova impressora usando uma porta existente ou criar uma nova porta** e clique em **Next**. Escolha o tipo de porta apropriado, como **Standard TCP/IP Port**, e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/63d2a6e9-f1a3-4f80-980e-bc6b03cb236b)

Insira o endereço IP ou a porta da impressora e clique em **Next**. O assistente tentará detectar a impressora. Siga as instruções para concluir a configuração da porta.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/7b84f2e7-4b20-4577-a313-0086a03137a5)

Selecione o fabricante e o modelo da impressora na lista para conseguir o driver específico. Clique em **Next** e siga as instruções para instalar o driver(Por eu não possuir nenhuma impressora, coloquei uma aleatória da lista).

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/6bfe731f-339e-4316-ba6a-f407e6e51216)

Dê um nome para a impressora e clique em **Next**. Escolha se deseja compartilhar a impressora e forneça um nome de compartilhamento, localização e comentário, se necessário. Clique em **Next** e depois em **Concluir** para adicionar a impressora.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/c1ea09f8-2f33-44e5-b444-c8ed062c54e2)

### Compartilhando a impressora

No **Print Management**, clique com o botão direito na impressora recém-adicionada e selecione **Printer Properties**. Vá até a aba **Sharing**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b574d72e-ec7a-48d4-b9aa-8489cd58a926)

Marque **Share this printer**. Dê um nome de compartilhamento e configure os drivers adicionais para diferentes sistemas operacionais, se necessário. Clique em **Apply** e depois em **OK**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/25aed947-af55-41ba-b834-304d1945c8df)

### Configurar Permissões da Impressora

Ainda nas **Printer Properties**, vá até a aba **Security**. Adicione usuários ou grupos que terão acesso à impressora. Configure as permissões (Imprimir, Gerenciar Impressão, Gerenciar Documentos). Clique em **Apply** e depois em **OK**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/9682583f-ef04-4c1b-9d4e-a8e4f4865648)

##  Instalar a Função DHCP

No **Server Manager**, clique em **Manage** e selecione **Add Roles and Features**. No assistente, selecione Role-based or feature-based installation e clique em **Next**. Selecione o servidor e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/cb80f2e7-3966-4e13-b56f-66659f3c56b9)

Na lista de funções, marque **DHCP Server**. Clique em **Next**.

Clique em **Add Features** se necessário.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/0043b7a2-80a5-448f-926d-76308d26e7c3)

Para poder utilizar o servidor DHCP precisaremos configurar um ip estático. Para fazer isso clique no icone de internet na barra de tarefas e entre nas configurações de rede.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4a1932a9-2648-438b-8bab-67037e0e7d7d)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/25bdd76a-0d30-4d93-800f-bfe390910d36)

Clique em **ethernet** e depois em **properties** e depois clique duas vezes em Internet Protocol Version 4.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/207a9231-94c2-4f42-8294-27bad6f0b99d)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/cc67cd91-137c-4e6d-824a-0b1f624d81ac)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/48f489cb-f0d0-4810-884d-a9f7176ba16a)

Agora configure o ip de acordo com sua internet.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/29882586-dc7c-4a4a-8f6d-e46fe016a5bc)

Clique em **Install** e aguarde a conclusão da instalação. Após a instalação, clique em **Close**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/00323472-c38b-499d-bf22-e7fe04e34236)

### Configurando o Serviço DHCP

No **Server Manager**, vá para **Tools** e selecione **DHCP**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/26703738-0de4-4d5b-9dce-e55e25cdc71f)

Na consola de gerenciamento DHCP, expanda o nó do servidor DHCP. Clique com o botão direito em "IPv4" e selecione **New Scope**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b113c763-d222-440a-b625-5bf60b05298f)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/7307b5a9-b2fe-4c11-8858-a499d5d5aa9d)

Clique em **Next** no assistente de Nova Área de Abrangência.

Nome e Descrição: Insira um nome e uma descrição para a área de abrangência. Clique em "Próximo".

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/8f714cb2-e5ae-4856-a6dc-081d8edc53cd)

**Endereço IP Inicial**: Insira o primeiro endereço IP no intervalo.
**Endereço IP Final**: Insira o último endereço IP no intervalo.

Clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/f44969fa-6cc5-40eb-8bc8-d6a70c7fe49f)

Se houver endereços IP que não devem ser distribuídos pelo DHCP, adicione-os nesta tela. Clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/f6e0cc28-53a7-49ae-bc3d-1037b057df8c)

Defina a duração do lease (o tempo que um dispositivo pode usar um endereço IP antes de precisar renovar). Clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/21e69137-d4b7-4855-a99c-7210e67cf5e6)

Selecione **Yes, I want to configure these options now** e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/e2efa626-f101-48d7-afad-80732e494da3)

Insira o endereço IP do gateway (roteador) padrão e clique em **Add**. Clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/d49b5251-e899-41e1-8459-b722b2f65f68)

Insira o endereço IP do servidor DNS preferencial e clique em **Add**. Insira o endereço IP do servidor DNS alternativo, se houver, e clique em **Add**. Clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/42f27cdb-6640-4f2c-bf06-4a2aaa669d9b)

Se sua rede usa WINS, insira os endereços IP dos servidores WINS, se não  ignore esta tela. Clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/8040b591-c79e-49f8-9b28-57ea6e32fc89)

Selecione **Yes, I want to activate this scope now** .Clique em **Next** e depois em **Finish** para finalizar a configuração.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/5177591d-3ac6-41c7-9140-24fa55b6b7a1)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/8aa0f26c-ef61-4b44-9c73-4d88a43d4460)

## Configurações Adicionais

### Configurar Reserva de Endereços IP

No console DHCP, expanda a área de abrangência que você criou, clique com o botão direito em **Reservations** e selecione **New Reservation**. Insira o nome da reserva, endereço IP, endereço MAC do dispositivo e uma descrição. Clique em **Add** e depois em **OK**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/3eff36e3-b9f6-4e34-88ec-792a490acf9c)

### Configurar Políticas DHCP

No console DHCP, clique com o botão direito na área de abrangência e selecione **New Policy**. Siga o assistente para configurar condições e configurações específicas para diferentes dispositivos ou usuários na rede.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/414b4b6f-c115-430e-b023-a9c3bd3ef264)


### Configurar Permissões de Firewall

Certifique-se de que o firewall do Windows está configurado para permitir tráfego DHCP. No **Painel de Controle**, vá para **System and Security** > **Windows Firewall** > **Advanced Settings**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4a5aace4-e03e-4615-9b89-c22d77613dfa)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/fcdb50b2-c0a9-405d-8cc5-33c5af9b9166)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/87abcd94-2a0b-463b-9e57-fec8d9b0d984)

Crie regras de entrada e saída para permitir o tráfego nas portas UDP 67 e 68.

Na tela **Assistente de Nova Regra de Saída**, selecione **Port** e clique em **Next**

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/8668f641-5562-44e1-8384-0953624236bf)

Escolha **UDP** como protocolo. Selecione **Specific local ports** e insira "67, 68". Clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/66417191-7b08-4aab-904c-39630b9b71c7)

Selecione **Allow the connection** e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/d05d17c1-9942-4eef-b704-9cd0833d9afa)

Marque todas as opções (Domínio, Particular, Pública) para que a regra se aplique a todos os tipos de rede. Clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/68f30acd-b986-4282-8358-713d20f6f044)

Dê um nome para a regra, como **Permitir DHCP - UDP 67 e 68 - Saída**. Clique em **Concluir**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/ce460a36-b945-4cf1-920f-f7db5edabc8b)

## Instalando o Active Directory Domain Services (AD DS)

### Instalando a função AD DS

No **Server Manager**, clique em **Manage** e selecione **Add Roles and Features**. No assistente, selecione Role-based or feature-based installation e clique em **Next**. Selecione o servidor e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/aa349cdf-7599-4ba4-b0b8-946041c7d2d1)

Selecione o servidor onde você deseja instalar o AD DS e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/b30bac3f-62fd-4fc2-8372-45c5baa1d71c)

Clique em **Add Features** se necessário.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/008cecd8-349f-4ebb-8e38-10aca31e9eb1)

Clique em **Next** até a chegar a opção de instalar, espere instalar.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/8283348f-35a4-4bd4-a7fc-9cecd9ec2355)

### Promovendo o Servidor a Controlador de Domínio (DC)

No Gerenciador do Servidor, clique no ícone de notificação (o triângulo amarelo) no topo. Clique em **Promote this server to a domain controller**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/794f054e-5ea6-4645-aae7-feb3a4cf1dee)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/82c4c5f2-116b-44e4-b3be-fd795f66c6d8)

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/d3cfd8d3-4f69-4fc6-b676-a7c763ca2580)

Se este é o primeiro controlador de domínio na rede, selecione **Add a new forest**. Digite o nome do domínio raiz (por exemplo, "exemplo.local") e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/5ad05eff-e3f7-4c1d-ab95-81cbb692a512)

Escolha o nível funcional do domínio e da floresta (Windows Server 2016 é recomendado). Insira uma senha para o modo de restauração dos serviços de diretório (Directory Services Restore Mode - DSRM). Clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/caab2e49-1dea-4d29-9d0d-ecc1f18f2e6a)

Deixe as configurações padrão e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/bcca881a-c036-4945-a630-92c3fc0b7734)

Deixe os caminhos padrão para o banco de dados, arquivos de log e SYSVOL. Clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/76e1a7fe-6e76-4d53-9627-02f8c5991b0f)

Revise as configurações e clique em **Next**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/4b05ce6a-8241-4e1d-8ba5-e8d61be060f2)

O assistente verificará se há pré-requisitos atendidos. Após a verificação, clique em **Install**.

![image](https://github.com/MtAraujo/Building-Servers/assets/70243609/75df7167-1559-4582-8db3-c336342be980)

Após a conclusão da instalação, o servidor será reiniciado automaticamente.

## Configurando o Acesso do Cliente

No cliente, abra "Configurações de Rede" e configure um endereço IP estático na mesma sub-rede do servidor AD DS. Configure o DNS preferencial para o endereço IP do servidor AD DS.

No cliente, abra **Painel de Controle** > **Sistema e Segurança** > **Sistema**. Clique em **Advanced system settings** no painel esquerdo. Na aba **Computer Name**, clique em **Change**.

Selecione **Domain** e insira o nome do domínio que você configurou. Clique em **OK**.

Quando solicitado, insira as credenciais de um usuário com permissões para adicionar computadores ao domínio (geralmente, um administrador de domínio).
Clique em **OK**.

Após ingressar no domínio, reinicie o computador cliente.