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

Pule a proxima tela do Ubuntu Pro e a tela de instalação do SSH pois não faremos uso deles. 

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









