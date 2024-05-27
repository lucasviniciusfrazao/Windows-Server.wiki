
Introduzir
Essa wiki documenta todas as etapas de implementação de um servidor Windows proposto pelo professor [Paulo Henrique Sousa Barbosa](https://github.com/agenteph) na disciplina de Redes de Computadores II do curso de Ciência da Computação do Instituto Federal de Educação, Ciência e Tecnologia do Maranhão - Campus Imperatriz (IFMA). Projeto implementado por [Lucas Vinícius Rodrigues Frazão](https://github.com/lucasviniciusfrazao)

Em toda nossa jornada iremos utilizar uma máquina virtual, mas após a criação da máquina virtual e execução do .iso todo o resto será igual a um computador real após a execução do pen-drive bootável. Irei considerar que você saiba criar e executar um pen-drive bootável (caso queira instalar em seu computador físico) e também instalar o [VitualBox](https://www.virtualbox.org/) em seu PC, mas se você não tem esse conhecimento de como fazer, aqui estão alguns links que te ajudam nisso:

[VirtualBox: Saiba o que é, como funciona e como instalar!](https://blog.b2bstack.com.br/virtualbox/)

[Como criar pendrive bootável Windows? Ó passo a passo!](https://blog.betrybe.com/tecnologia/pen-drive-bootavel-windows/)

[Como dar boot no computador pelo pendrive](https://tecnoblog.net/responde/boot-pen-drive-windows-mac/).

Espectacular do computador
Processador: Intel® Core™ i5-9300H CPU @ 2.40GHz × 8
Memória ram: 8GB
Placa de vídeo: GTX 1650
Sistema operacional: Linux Pop!_OS 22,04 LTS
Disco: SSD NVMe m.2 512GB
Placa de rede: Gigabit

Instalando servidor
Baixando .iso
Para baixar a .iso vamos para o site oficial da Microsoft que fica neste link https://www.microsoft.com/pt-br/evalcenter/download-windows-server-2016 baixar a versão em Inglês de 64 bits

⁇essa versão que você usa é apenas de teste, sendo possivel utilizar por apenas 180 dias grátis, caso queira implementar como servidor de produção de recomenda-se comprar uma licença oficial.

imagem

Criando máquina virtual
Agora que já temos o .iso vamos criar nossa maquina virtual, basta abrir o VirtualBox clicar em Novo

imagem

Irá abrir uma janeiro como essa, e nela você coloca o nome da sua maquina vital, selecionará a .iso e irá marca a opção pular instalação desassistida (Caso não marque essa opção irá apresentar uma falha na instalação) agora após isso é só clicar em Próximo

imagem

Agora vamos configurar o hardware da nossa maquina virtual, essa parte é muito relativa ao hardware que você tem, o recomendado é que você utilize os homens da medida da capacidade do seu computador, tanto em CPU quanto em menmória RAM. Depois é só clicar em Próximo

imagem

Essa parte irei 30GB de disco para ser usado pela maquina vital, e conforme o espaço que você tem disponível poder colocar mais, porém não devemos homens que 30GB pois pode não ser sufuciente para o sistema dependente que para intalar. Após isso é só clicar em Próximo

⁇ Recomendado colar água de 30GB

imagem

Aqui um resumo das configurações, aperte em Finalizar

imagem

Instalando Windows
Antes de iniciamos desativar a rede durante a instalação para que a instalação seja mais rápida, pois caso contrario iría ser feito vários downloads e atualizações durante a instalação.

Para isso vamos em Configurações.

Captura de tela de 2023-03-21 22-27-36

Depois seleción Rede, na janela de rede em Conectado a, seleção a opção Ponte placa em modo (é tão longe o computador virtual pegar o ip da sua rede real, dessa forma tornado possivel conectamos ao servidor mais tarde) e na opção avançado desmarque a caixinha de Cabo conectado (isso fará nossa instalação ser mais rápida, pois não irá baixar atualizações durante a instalação o que pode causar demora).

imagem

Neste momento é só abrir na setinha verde Inicial para ligar a maquina virtual.

Captura de tela de 2023-03-21 22-27-36

Aguarde o sistema inicial

imagem

Aqui você pode abrir em Próximo

imagem

Clique em Instale agora

imagem

Aqui vamos selecionar a versão do nosso Windows que será a Avaliação Padrão 2016 (Desktop Experience) que no caso é a segunda opção. Aperte Próximo

imagem

Vamos aceitar os termos e abrir em Próximo

imagem

Agora vamos selecionar a segunda opção, que é a instalação personalizada.

imagem

Vamos selecionar o disco e abrir em Próximo

imagem

Após isso vamos aguardar a instalação ser finalizada.

imagem

Após finalizar essa etapa o sistema será reiniciado automaticamente

Depois de reinar será pedido que você cria uma senhora para o servidor, e após criada é só abrir em Acabamento

⁇ É altamete recomendado que você cria uma a senhora forte para o seu servidor em produção!

⁇ A senhora necessita ter letras maiúsculas, minúsculas e números!

imagem

Agora podemos entrar no nosso servidor, para aparecer a tela de minha filha Ctrl + Alt + Excluir

imagem

Caso você tenha problemas que eu tenho que fazer como teclas não funciona, você pode usar um teclado virtual para prevenir esse botões, é só ir em Entrada depois Teclado e depois em Teclado Tela.

gif

Descobri outro método mais fácil para controlar esse problema, é só ir em Entrada depois Teclado e Inserir Ctrl + Alt + Del

Gravação de tela-de-27-05-2023-13_28_26

Visão Geral
Após instalar nosso servidor temos essa tela inicial

imagem

Agora vamos abrir o programa Gestor de Servidores (que é o uma fermenta de gerenciamento do servidor feito para facilitar a administração e o monitoramento), caso esse programa já não tênue aberto automaticamente.

:warnig: Para abrir qual quer programa que eu mensionar você pode ir na lupa na barra inferior e logo após escrever o nome do programa.

imagem

Essa é a priicipal tela que vamos usar durante toda nossa jornada desde temos no lado esquerdo temos Dashboad, Servidor Local, Todos os Servidores o o Serviços de Arquivo e Armazenamento que:

Em Dashboad você pode ver o status geral do seu servidor de forma resumida.
imagem

Em Servidor Local é sempre várias como informações do servidor, como nome, data e hora, atualizações, firewall entre outros.
imagem

Em Todos os Servidores todos os servidores conectados (sim, é possível gerenciar um servidor apartir do outro)
imagem

Em e em Serviços de Arquivo e Armazenamento é o serviço de compartilhamento de arquivo que já vem instalado no servidor, porém não é recomendado usar ele com a configuração que veio, vamos ajustar isso mais longe.
imagem

No canto superior direito temos as opções Maneger e Ferramentas a onde:

O Maneger é sempre possível adicionar ou remover funções e recursos, adicionar servidores, criar grupos de servidores e gerenciar como propriedades do servidor.

imagem

O Ferramentas é sempre nossas ferramentas, ou seja, como configurações de todas como funções e recursos adicionados no servidor.

imagem

Atualizando
Antes de tudo vamos atualizar nosso servidor, isso é extremo importante porque devemos fazer o windows desatualizado se tornado-o vulnerável a ataques de invasores, dessa forma para atualizarmos vamos em Atualização do Windows

imagem

Agora vamos em Verifique se há atualizações

⁇Casa você está fazendo em uma maquina vital apenas de teste como eu, atualize somente se você estiver alocado muito espaço em disco para seu windows caso contrário poder encher a memoria e corromper a máquina.

imagem

Aguarde o tempo que for nessesário para atualizar tudo, recomenda-se tirar um dia só para desembaraçar ele atualizando.

imagem

⁇após atualizar o servidor reinicie!

Configurações iniciais
Configurando Nome
Agora com tudo beleza vamos em Servidor Local, aqui será sobre vamos fazer como primeiras configurações.

Vamos começar trocando o nome do servidor, para isso vamos clicar no nome do servidor.

imagem

Depois clique em Mudar

imagem

Aqui você escolhe o nome do servidor, escolhe um bom nome para servidor é importante pois ajuda a identifica-lo na rede, assim para uma boa escola de nome você pode seguir essas características, como ser descrição (Um nome que reflita a finalidade ou função do servidor), conciso (Mantenha o nome curto e objetivo) e consistente (Mantenha uma convenção de nomenclatura consistente em toda a infra-estrutura).

Não há meu caso escolhi SRVIFMAELVIS01 onde SRV significa Servidor, não, IFMAELVIS para dizer que é um servidor do ELVIS no IFMA e 01 para dizer que é o servidor número 1, para o caso exirem mais eles seram nomeados 02, 03.

imagem

Após isso clique em OK

imagem

Avisa que o computador precisa ser reiniciado para aplicar a alterações, aperte OK

imagem

E por fim aperte em Reinicie Agora para reinar o servidor

imagem

Configurando hora
Agora vamos acertar a hora do servidor, apesar de não parecer importante acertar a hora do servidor ela é de muita importância, todos os logs do sistema ficam registrados como horas afeta diretamente os registros de eventos e auditório, e caso essas horas estes erradas o servidor pode aprender erros de sincronização de eventos, e, além seus logs estaram todos com as horas erradas difultando a resolução do problema, para que tais problemas não ocorra vamos arrumar a hora indo em Fuso Horário

imagem

Clique em Alterar Fuso Horário

imagem

Troque a zona para aonde seu servidor irá operar. no meu caso coloquei horário de Brasília e aperte OK

imagem

imagem

Agora vamos em Tempo Internet

imagem

Agora clique em Alterar configurações

imagem

E aqui vamos trocar o servidor time.windows.com pelo time.nist.gov é recomendado fazer isso porque é operado pelo Instituto Nacional de Padrões e Tecnologia dos Estados Unidos (NIST) e oferece um serviço de tempo além de terem vários servidores espalhados pelo mundo e pela confiança pois o NIST é uma instituição respeitada e conferável em relação a padrões de medição e tempo.

imagem

Após isso aperte Ok

imagem

Aperte Ok nova para fechar a janela

imagem

Configurando IP
Agora vamos configurar o IP para isso vamos em Ethernet

imagem

Clique com o botão direito do mouse encima da sua placa de rede que usa e depois clique em Propriedades

imagem

Procure por IPV4 e depois clique em Propriedades novamentar

imagem

Aqui selecione a 2o opção para colocar o ip manualmente, pois não queremos que o IP do servidor mude.

A configuração que fiz no meu foi a sequinte:


IP address: 192.168.43.227
Subnet mask: 255.255.255.0
Default Geteway: 192.168.43.1

Preferred DNS server: 127.0.0.1
Alternate DNS server: 1.1.1.1

O DNS principal envia o texto é para que não haja problemas futuros e como servidor segundo coloquei o 1.1.1.1 que é o servidor DNS da Cloundflare. Após isso aperte OK

⁇ O IP que você coloca em seu servidor será de acordo com a sua rede, no meu caso a minha rede é a 192.168.43.0/24 com o Gateway 192.168.43.1

imagem

Aparecerá essa janela e é só aperta em Sim

imagem

Após isso temos nosso servidor pronto para recerber as primeiras funções e recursos.

⁇Sempre verifique se o Windows Defender, Windows Firewall e o IE Enhenced Security Configuration se estão ativos, além disso, verifique por novas atualizações e atualize seu servidor sempre!

⁇Nunca desative o Windows Defender e o Windows Firewall!

imagem

IIS e FTP
Sobre
O IIS (Serviços de Informação Interneté um servidor web feito pela Microsoft para Windows. Ele fornece uma plataforma robusta e escalável para hospedar e entrar sites, serviços web, aplicativos e outros conteúdos na Internet ou em uma rede local.

FTP (Protocolo de Transferência de Ficheirosé um protocolo de rede utilizado para transferir arquivos entre computadores pela rede. Ele permite a transferência de arquivos eficientes de um computador para outro, independente do sistema operacional em uso.

Instalando
Vamos em Gerente clícamos em Adicionar regras e recursos

imagem

Aqui ele mostra algumas recomendações, como já fizemos tudo como recomendado vamos marcar ignorar esta página por padrão para não aparecer novamente e abrir em Próximo

imagem

Como vamos instalar na nossa maquina local vamos apenas Próximo

imagem

Aqui você escolhe em qual servidor quer instalar, porém como só tem o nosso caminho aberto Próximo

imagem

Nessa tela é uma lista de todas as funções disponíveis para seu servidor windows, se você observar cada uma dessas funções tem uma breve descrição, como vamos instalar o ISS vamos marcar ele

imagem

Aqui se pergunta se você quer adicionar os recursos nessário para a função funcional, vamos clicarem Adicionar recursos

imagem

Aperte em Próximo

imagem

Aqui pergunta se você quer adicionar alguma coisa características no nosso caso não será nessário, aperte em Próximo

imagem

Aqui é um pequeno resumo sobre o serviço e a instalação, aperte Próximo

imagem

Aqui é sobre vamos escolher quais recursos vamos instalar junto com nossa função, marquei as funções que vamos utilizar, é só seleciona-las e aperte Próximo

imagem

imagem

Marque o FTP para ser instalado junto. Aperte Próximo

imagem

Agora ele mostra um resumo da sua instalação, mas antes vamos exportar nossa configuração, essa exportação é muito útil porque ela gera um relatório de tudo que foi instalado, é muito importante para a auditoria do sistema

Para isso vamos clicar em Configurações de Exportação

imagem

Escolha uma massa ponha um nome para seu arquivo e clique em Salvar

imagem

Agora é só Instalar

imagem

Após ums instantes sua função estará instalada. Após isso aperte Fechar

imagem

imagem

Aqui podemos ver que a função já está funcionando, basta acessar o ip do seu servidor pelo navegador que aparecerá uma tela igual essa

imagem

Configurações
Você pode acessar como configurações do serviço indo em Ferramentas e depois procurar pelo nome do serviço que nesse caso está escrito Gerente de Serviços de Informação da Internet (IIS)

imagem

Aqui vamos clicar no nome do nosso servidor que está na lateral esquerda para aparecer as configurações dele

imagem

Aqui vem todas as configurações que podemos fazer na nossa função, vemos no lado direito as opções de reiniciar, começar e parar da função

imagem

Clicando com o botão direito do mouse sobre o nome do nosso servidor vemos mais opções como, Adicionar site e Adicionar FTP

imagem

Na categoria ISS clicando em Documento Padrão poder ver os documentos padrão do site

imagem

Aqui vemo-nos a fazer uma massa no arquivo do site que é entregue pelo servidor fica que é em C:/inetpub/wwwroot

 Mostrando.pasta.onde.fica.o.site.webm 
Na categoria ISS clicando em Autenticação podemos ver como configurações de autenticação

imagem

Podendo habilitar ou incapacitar caso queira clicando com o botão direito do mouse

imagem

Vamos adicionar um novo site, para isso vamos criar um site no servidor clicando com o botão direito do mouse encima do nome do servidor e depois em Add site.

⁇Uma porta já utilizada por outra função, caso contrário ira apresentar erro no seu servidor

 Criando.novo.site.webm 
Aqui vamos criar o arquivo index.html para ser exposto no nosso novo site.

 criando.index.html.webm 
Aqui vamos liberar a porta 8080 como configuramos no nosso site no firewall para que máquinas externas possam acessar nosso site.

 liberando.porta.no.firewall.webm 
Vemos que está tudo funcionando

imagem

Caso queira modificar as páginas de erro você pode ir na categoria ISS clicando em Páginas de erro você pode ver todos os arquivos estão ou trocar o arquivo.

imagem

Agora vamos criar um certificado ssl auto assinado.

 Criando.certificado.auto.assinado.webm 
Após criado o certificado agora vamos adicionar em nosso site de teste

 Adicionando.protocolo.https.no.site.de.teste.webm 
Essa tela aparece por conta de o certificado ser auto assinado, como ele não é autenticado eu nenhuma certificadora o navegador considera o site como perigoso, mas basta em Avançado e depois em Aceite o risco e continue

Captura de tela de 2023-05-27 21-32-39

Aqui vamos entrar no site funcionando com nosso certificado SSL

Captura de tela de 2023-05-27 21-33-16

Em Restrições de endereço IP e domínio podemos adicionar ou remover restrições por ip ou domínio.

 Adicionando.e.removendo.restricoes.por.ip.webm 
Samba
sobre
O Samba é também uma solução de compartilhamento de arquivos e também de impressoras, ele é amplamente utilizado em redes mistas com diferentes sistemas operacionais, oferendo uma forma simples e segura de compartilhar recursos em uma rede local ou na internet.

Instalando
Aqui vamos instalar a função, é só seguir os passos do vídeo que será instalado o samba corretamente.

Configurando
 Instalando.funcao.samba.webm 
Em ferramentas e em Gerenciador de Resouce de Servidor de Arquivos vamos encontrar essa tela onde faros todas as configurações necessárias

imagem

Em Gestão de Cotas em e Quatas você pode adicionar limites de utilização de recursos da massa como limitar a quantidade de MB que a massa pode conter

imagem

Em Modelos de Quatas você pode usar uma dessas configurações já pronto para usar em sua pasta compartilhada

imagem

Em Gerenciamento de Telas de Arquivos e Telas Arquivo você pode adicionar regras como aceitar somente um tipo de arquivo ou todos os tipos exceto um específico como .exe

imagem

Em Modelos de Telas de Arquivo você pode usar uma dessas configurações, e caso queira criar sua própria configuração, você pode clicar com o botao direito do mouse e depois em Criar Modelo de Tela de Arquivo e criar sua configuração.

imagem

Agora em Relatórios Gerenciamento Armazenamento é sobre configuramos os relatórios que nosso servidor irá gerar sobre tudo que está acontecendo no servidor, é muito importante para a auditoria caso haja algum problema.

Algumas das configurações disponíveis:

Configurar o local de armazenamento dos relatórios: Você pode especificar o local desde os relatórios serão armazenados. Pode ser um caminho local ou um caminho de rede compartilhado.

Agendamento de relatórios: É possível configurar agendas para a geração automática de relatórios sobre o uso e as cotas de arquivos. Estes relatórios podem ser executados periodicamente conforme a configuração definida.

Configurar notificações: É possível configurar notificações por email para alertar os administradores sobre eventos específicos relacionados ao uso e às cotas de arquivos. Por exemplo, você pode ser notificado quando uma cota de arquivo atingir um determinado limite.

Personalização de relatórios: O Gerenciador de Recursos de Servidor de Arquivos oferece opções para personalizar os relatórios gerados. É possível selecionar os tipos de relatórios a serem gerados, especificar os dados a serem incluídos nos relatórios e personalizar o formato dos relatórios.

 Relatórios.Tarefas.webm 
Em e em Tarefas de Gerenciamento de Arquivos podemos ver todas as atividades que estão chegando agora, como não tem niguém usando meu servidor agora ele está vazio.

imagem

Agora vamos voltar para o gestor do servidor e em Serviço de Arquivo e Armazenamento > Partilhas vamos criar nossa massa compartilhada. no meu já existe algas massas compartilhadas mas no seu estará vazio. Para iniciarmos o assistente clicamos com o botão direito do mouse e depois em Nova shere.

imagem

Nessa parte vamos escolher SMB Shere - Avançado para termos acesso a todas as configurações.

Captura de tela de 2023-06-17 18-34-33

Nessa tela é sobre vamos escolher qual massas vamos compartilhar, vamos selecionar Digite um caminho personalizado para selecionarmos uma massa personalizada e logo após clicamos em Navegador.

Captura de tela de 2023-06-17 18-35-10

Agora vou criar uma massa na raz do sistema com o nome COMPARTILHAMENTO clicado em Nova Pasta e depois vamos clicar em Selecione Pasta para selecionar uma massa.

Captura de tela de 2023-06-17 18-35-50

Agora é só abrir em Próximo

Captura de tela de 2023-06-17 18-35-59

Aqui não alteramos nada, se quiser pode colocar uma descrição para uma massa.

Captura de tela de 2023-06-17 18-36-27

Aqui nessa parte temos as seguintes opções:

Enable Access-based Enumeration (Habilitar Enumeração Baseada em Acesso): Essa opção permite controlar a visibilidade dos arquivos e pastas compartilhados com base nas permissões de acesso dos usuários. Quando habilitada, apenas os itens para os quais o usuário tem permissão serão visíveis ao navegar pelo compartilhamento.

Permitir cache de compartilhamento (Permitir o cache do compartilhamento) permite que os arquivos do compartilhamento sejam armazenados em cache nos clientes que acessam o compartilhamento. O objetivo dessa opção é melhor o desenho e a velocidade de acesso aos arquivos, especialmente em cenários em que há muitos acessos aos arquivos repetitivos.

Encrypt Data Access (Acesso de Dados Criptografado): Quando habilitada, essa opção aplica criptografia aos dados que estão sendo acessados no compartimento de massa. Isso ajuda a proteger a confidencialidade dos dados durante a transmissão pela rede.

Iremos deixar todas essas opções ativas.

Captura de tela de 2023-06-17 18-36-38

Aqui vamos personalizar as permissões de uso, para isso vamos clicar em Personalizar Permissões.

Captura de tela de 2023-06-17 18-36-45

Na janela que acabou de abrir vamos apagar todas as permissões já predefinidas clicando em Desativar a Herança e depois em Remova todas as permissões herdadas deste objeto para removedor todas as permissões.

Captura de tela de 2023-06-17 18-36-52

Após removido vamos clicar em Adicionar > Seleccione um principal > avançado

Captura de tela de 2023-06-17 18-37-19

Agora vamos clicar em Encontre Agora e depois selecionar o tipo de usuário.

imagem

Após selecionar o tipo, vamos escolher como permissões que esse tipo de usuário terá. você pode fazer isso para quantos tipos quiser e até para usuários específicos.

Captura de tela de 2023-06-17 18-38-08

Após adicionados como permissões vamos clicar em OK.

Captura de tela de 2023-06-17 18-39-41

Vamos para uma próxima tela clicando em Próximo.

Captura de tela de 2023-06-17 18-39-53

Aqui é só Próximo novamentar.

Captura de tela de 2023-06-17 18-40-30

Nessa tela podemos escolher as quotas caso você queira aplicar alguma do template é só selecionar e abrir Próximo.

Captura de tela de 2023-06-17 18-40-45

Aqui ele mostra um resumo das configurações. Agora é só abrir em Criar.

Captura de tela de 2023-06-17 18-40-53

Aqui vamos que o compartilhamento foi criado com sucesso.

Captura de tela de 2023-06-17 18-40-58

Aqui podemos ver que nossa massa está sendo compartilhada.

Captura de tela de 2023-06-17 18-41-09

DHCP
sobre
O DHCP (Dynamic Host Configuration Protocol) é um protocolo de rede utilizado para fornecer configuração automatizada de endereceços IP e outras informações de rede para dispositivos em uma rede. Ele simplifica a administração de redes, eliminando a necessidade de configurar manualmente cada dispositivo individualmente.

Instalando
Instalando DHCP, após finalizar a instalação, não faça o seu melhor ajuste que é muito importante.

 Instalação.DHCP1.webm 
Após instalar clique em Configuração completa do DHCP para finalizar a configuração, não se configura na hora configurada, pode não funcionar corretamente o seu serviço de DHCP. Após finalizar é só fechar.

 Instalação.DHCP2.webm 
Configurando
Em Ferramentas > DHCP vamos checar nessa tela onde faremos nossas configurações de DHCP

imagem

Clicando com o botão direito do mouse encima IPV4 vamos clicar na opção Novo Escopo para configurarmos nosso serviço.

imagem

Aqui nessa tela vamos definir o nome da nossa configuração e a sua descrição

Captura de tela de 2023-06-17 21-27-19

Nessa tela vamos definir uma faixa de IP que o DHCP irá entrar para as máquinas, no meu caso eu coloquei a faixa de 20 a 254, logo abaixo vamos configurar a mascara de rede que no meu caso coloquei no tamanho 24 e com submascara de 255.255.255.0

Captura de tela de 2023-06-17 21-28-43

Nessa parte é você que configura uma faixa a qual deseja excluir, essa configuração é para o caso você que desenha uma faixa de IP que entra em uma faixa que colocou anteriormente, como não é o nosso caso vamos passar para a próxima configuração.

Captura de tela de 2023-06-17 21-29-06

Aqui vamos configurar o tempo que uma máquina permanece com o mesmo IP que é um aspecto importante do DHCP que determina o tempo um dispositivo que pode usar um servidor IP DHCP antes de renovar a solicitação.

Esse tempo é importante pois há ambientes com alta rotatividade de dispositivos como shoppings que caso esse tempo seja muito alto, logo logo os IPs disponíveis acabariam fazendo com que novos disponivos não consigam se conectar na rede.

Você já tentou se conectar em alguma redes dessas e receber a mensagem "Não foi possível obter endereceço IP" isso acontece devido a esse problema, e para evitar isso deve configurar esse tempo de forma condizente ao ambiente em que esse servidor funciona.

No nosso caso coloquei o tempo de 1 dia para renovar os IPs das máquinas.

Captura de tela de 2023-06-17 21-29-24

Agora é abrir em Próximo

Captura de tela de 2023-06-17 21-30-01

Aqui é um conjunto de definições que são usadas como maquinas irão receber, no meu caso eu coloquei para o Gateway ser o próprio servidor.

Captura de tela de 2023-06-17 21-30-51

Aqui é um definimos os servidores DNS que as máquinas iram receber no meu caso coloquei para que o principal servidor seja o meu servidor e o segundo sendo o 1.1.1.3

Captura de tela de 2023-06-17 21-31-45

Aqui é só Próximo.

Captura de tela de 2023-06-17 21-32-15

E Próximo novamentar.

Captura de tela de 2023-06-17 21-32-20

Agora é só Acabamento

Captura de tela de 2023-06-17 21-32-25

Aqui podemos ver nossa configuração

Captura de tela de 2023-06-17 21-32-35

Indo em nossa configuração vemos a macarrão Reserva, clicando com o botão direito do mouse e depois em Nova Reserva poder criar IPs reservados para máquinas específicas, como por exemplo uma impressora.

Captura de tela de 2023-06-17 21-38-29

Aqui poderos ver nossa reserva criada.

Captura de tela de 2023-06-17 21-38-48

Clicando com o botão direito do mouse encima IPV4 vamos clicar na opção Reconciliar Todo o Escopo depois em Verificar, para verificarmos se nossa configuração está Ok, como podemos ver aqui está Ok.

imagem

Clicando com o botão direito do mouse encima IPV4 vamos clicar na opção Propriedades e ativar a opção de atualizar as estatísticas e vamos definir para atualizar acada 8 horas.

Captura de tela de 2023-06-17 22-21-18

Clicando com o botão direito do mouse encima IPV4 vamos clicar na opção Exibir estatistas para vermos as estatísticas do nosso DHCP.

Captura de tela de 2023-06-17 22-21-34

Serviço de Impressão
Sobre
O Print and Document Services (Serviços de Impressão e Documentos) é um conjunto de recursos e serviços que permitem a administração centralizada de impressoras, gerenciamento de arquivos de impressão e compartilhamento de documentos. Ele fornece uma infraestrutura para configurar, gerenciar e monitorar impressores e documentos em uma rede.

Instalando
Essa primeira parte você já deve estar acostumado a mexer então citarei somente os passos existentes.

Passo 1

Captura de tela de 2023-06-01 17-28-04

Passo 2

Captura de tela de 2023-06-01 17-28-14

Passo 3

Captura de tela de 2023-06-01 17-28-37

Passo 4

Captura de tela de 2023-06-01 17-39-55

Passo 5

Captura de tela de 2023-06-01 17-40-01

Passo 6

Captura de tela de 2023-06-01 17-41-13

Passo 7

Captura de tela de 2023-06-01 17-41-30

Passo 8

Captura de tela de 2023-06-01 17-41-39

Passo 9

Captura de tela de 2023-06-01 17-42-20

Passo 10

Captura de tela de 2023-06-01 17-44-03

Configurando
Para abrirmos a janela de configuração dessa função vamos em Ferramentas depois em Gestão de Impressão

Captura de tela de 2023-06-01 17-44-55

Essa é a janela onde configuramos todos os detalhes dessa função

Captura de tela de 2023-06-01 17-45-12

Em Servidores de Impressão é uma ficam todos os servidores de impressão dentro dele tem as massas Motoristas que guarda todos os drivers das impressoras, o Formulários que guada todas as formas de papel que pode ser impressa, como Portos que guarda todas as portas de cada impressora, e a Impressões que guarda todas as impressoras.

Captura de tela de 2023-06-01 17-46-12

Agora vamos adicionar uma porta padrão para as impressoras vamos clicar com o botão direito encima do servidor e logo após clicar em Propriedades

Captura de tela de 2023-06-01 17-46-52

Vamos na aba Portos e vamos clicar em Adicionar Porta depois em Padrão TCP/IP em Novo Porto

Captura de tela de 2023-06-01 17-47-59

Aqui você está colocando o IP da impressora e a porta.

Captura de tela de 2023-06-01 17-48-31

Aqui é só Próximo.

Captura de tela de 2023-06-01 17-49-34

Agora é só abrir em Acabamento

Captura de tela de 2023-06-01 17-49-46

Aqui podemos ver nossa porta adicionada

Captura de tela de 2023-06-01 17-49-54

Agora vamos adicionar um drive para uma nova impressora, basta vim na aba Motoristas e depois em Adicionar

Captura de tela de 2023-06-01 17-50-03

Aqui é só Próximo

Captura de tela de 2023-06-01 17-50-09

Aqui é só escolher se é 32 ou 64 bits, no meu meu caso é 64.

Captura de tela de 2023-06-01 17-50-13

Aqui você pode escolher o driver para instalar, já vem com vários drivers, escolhi um que já vem com o servidor para instalar.

Captura de tela de 2023-06-01 17-50-18

Após isso é só clicar em Acabamento e temos nosso driver da impressora instalado

Captura de tela de 2023-06-01 17-50-26

Aqui podemos ver o driver que acabamos de adicionar

Captura de tela de 2023-06-01 17-50-32

Podemos ver a página web, que fica em 127.0.0.1/printers/, que a função fornece para vermos se está funcionando, porem não temos nenhuma impressionora instalada ainda por isso está vazio.

Captura de tela de 2023-06-01 17-59-12

Agora vamos adicionar uma impressora vamos clicar com o botão direito do mouse encima de Impressoras e depois em Add Impressora

Captura de tela de 2023-06-01 18-14-03

Vamos clicar em Adicionar uma nova impressora usando uma porta existente para adicionar uma impressora em uma porta existente.

Captura de tela de 2023-06-01 18-15-44

Vamos clicar em Instalar um Novo Driver para instalar um novo drive para essa impressora

Captura de tela de 2023-06-01 18-15-49

Podemos escolher o Driver pela tela que vimos anteriormente

Captura de tela de 2023-06-01 18-15-59

Aqui você pode escolher um nome para uma impressora para melhor indentifica-la

Captura de tela de 2023-06-01 18-16-34

Após isso é só clicar em Acabamento

Captura de tela de 2023-06-01 18-16-41

Agora podemos voltar a página web das impressoras e ver ela adicionada lá

Captura de tela de 2023-06-01 18-17-05

Clicando nela temos mais detalhes, aqui podemos ver todas as impressoras, pausar, resumir, cancelar a impressão de todos os documentos tanto para o documento quanto para a impressora.

Captura de tela de 2023-06-01 18-17-20

Indo em Propriedades podemos ver mais detalhes sobre uma impressora

Captura de tela de 2023-06-01 18-17-26

Active Directory
Sobre
O Active Directory é um serviço de direção desenvolvido pela Microsoft e é uma das principais ferramentas de gerenciamento de rede em ambientes baseados no sistema operacional Windows Server. Ele fornece uma estrutura centralizada para armazenar, organizar e gerenciar informações sobre usuários, computadores, grupos e outros objetos de rede em um domínio.

Outros pontos sobre o Active Directory:

Diretório Hierárquico: O Active Directory é baseado em uma estrutura hierárquica de objetos. O objeto principal é o domínio, que é uma unidade lógica de gerenciamento de rede. Vários domínios poder ser agrupados em uma floresta, que é uma coleção de domínios conectados.

Autenticação e Autorização: O Active Directory é responsável pela autenticação e autorização dos usuários em um domínio. Ele verifica como credenciais dos usuários durante o processo de login e conceder ou nega acesso com base nas permissões definidas.

Gerenciamento de Políticas: O Active Directory permite que os administradores definam e gerenciem políticas de segurança, políticas de grupo e configurações de direção em toda a rede. Isso ajuda a garantir consistência e conformidade nas configurações dos computadores e usuários.

Serviços de Nomes: O Active Directory fornece serviços de nomes, como sistema de nomes DNS (Domain Name System), etc, que permite uma resolução de nomes de domínio em enderecos IP e vice-versa.

Replicação de Dados: O Active Directory offerece recursos de replicação, o que significa que as informações de diretório são replicadas em vários controladores de domínio em uma rede. Isso garante a disponibilidade e a redundância dos dados.

Gestão Centralizada: Com o Active Directory, é possível gerenciar centralmente usuários, grupos, computadores e outros objetos de rede. Isso simplifica as tarefas administrativas, permitindo o gerenciamento eficiente de grandes redes.

Integração com outros Serviços Microsoft: O Active Directory é amplamente integrado com outros serviços e produtos da Microsoft, como Exchange Server, SharePoint e muitos outros. Isso permite a sincronização de informações e a colaboração entre diferentes aplicativos e serviços.

Essa é uma fermentação da Microsoft que é bastante útil em ambientes corporativos por essa gama de possibilidades e funções.

Instalando
Essa primeira parte você já deve estar acostumado a mexer então citarei somente os passos existentes.

Passo 1

Captura de tela de 2023-06-05 23-12-01

Passo 2

Captura de tela de 2023-06-05 23-11-53

Passo 3

Captura de tela de 2023-06-05 23-12-06

Passo 4

Captura de tela de 2023-06-05 23-12-11

Passo 5

Captura de tela de 2023-06-05 23-12-18

Passo 6

Captura de tela de 2023-06-05 23-12-24

Após instalar vamos clicar em Promova este servidor um controlador de domínio casa não clique nessa configuração a função instalada não irá funcionar corretamente.

Captura de tela de 2023-06-05 23-12-51

Caso tenha fechado a janela sem querer pode clicar na bandeira no canto superior direito que aparecerá a opção para você clicar.

Captura de tela de 2023-06-05 23-13-11

Aqui vamos selecionar a opção Adicionar uma nova floresta logo abaixo é só escolher o nome do domínio que irá usar, no meu caso escolhi IFMA.ELVIS

Captura de tela de 2023-06-05 23-13-58

Em Nível funcional da floresta é reconmendado sempre deixar uma versão anterior do servidor para maior compatibilidade com os computadores que iram se conectar a ele, ja em Nível funcional do domínio vamos dar a versão actual do nosso servidor, logo abeixo vamos marcar a opção do servidor de DNS e depois vamos criar a nossa senhora de administrador.

⁇Crie uma senhora com letras maiúsculas e minúsculas, números e caracteres especiais! para maior segurança.

Captura de tela de 2023-06-05 23-17-56

Aqui é só Próximo

Captura de tela de 2023-06-05 23-18-05

Aqui você escolhe o nome da NetBios do servidor

Captura de tela de 2023-06-05 23-18-27

Aqui vamos abrir em Próximo

Captura de tela de 2023-06-05 23-18-42

Aqui mostra um resumo das configurações que fazem, vamos abrir em Próximo

Captura de tela de 2023-06-05 23-19-09

Aqui ele irá fazer uma análise no computador se está tudo OK estes avisos em amarelo são normais de acontecer, porém caso tenha algum aviso vermelho é por que tem problema crítico em seu servidor, nesse caso você teria que resolver o problema antes de continuar, ai é só abrir em Instalar.

Captura de tela de 2023-06-05 23-19-28

Após a instalação ser concluida seu computador deverá ser reiniciado.

Captura de tela de 2023-06-05 23-20-11

Captura de tela de 2023-06-05 23-20-24

Captura de tela de 2023-06-05 23-21-46

Após ligar novo vemos que a tela inicial mudou, e agora para você poder acessar o servidor deverá usar a nova senhora criada anteriormente.

Captura de tela de 2023-06-05 23-29-03

Configurando
Para iniciarmos nossa configuração em Ferramentas depois em DNS.

Captura de tela de 2023-06-05 23-29-59

Aqui nessa tela você pode configurar seu DNS e ver como configurações pré-definidas

Captura de tela de 2023-06-05 23-30-28

Caso você cria uma nova configuração de DNS você pode clicar com o botão direito do mouse encima do nome de dominio que escolhe e aparecerá várias configurações como Novo Host e Novo Alias

Captura de tela de 2023-06-05 23-30-43

Clicando em Novo Host temos essa janela que você pode adicionar seu host aqui, essa configuração é bastante útil caso queira que um determinado site não se encontra acessado, bastando colocar o ip que leve para sua própria página, por exemplo se a pessoa entrar em youtube.com ela cairia no site da empresa ao invés do youtube original.

Captura de tela de 2023-06-05 23-31-54

Agora vamos em ferramentas depois em Usuários e Computadores do Active Directory

Captura de tela de 2023-06-05 23-29-59

Nessa janela é sobre vamos fazer toda a configuração de políticas de grupos do windows. Podemos ver na massa Usuários vários usuários, porém não criemos nossos usuários nessa massa pois ficaria muito bagunçado.

Captura de tela de 2023-06-05 23-32-51

Para resolver isso vamos encima de IFMA.ELVIS vamos clicar com o botão direito do mouse após vamos clicar em Novo depois em Unidade Organizacional para criarmos uma unidade organizacional como por exemplo um conjunto da empresa

Captura de tela de 2023-06-05 23-33-33

Aqui coloquei o nome da unidade de alunos, desde ficará separado todos os alunos, por exemplo se fosse uma escola. Também criei uma unidade para professores.

Captura de tela de 2023-06-05 23-34-05

Agora clicando encima da Unidade dos professores com o botão direito do mouse depois em Usuário vamos criar um novo usuário.

Captura de tela de 2023-06-05 23-34-15

Nessa tela não tem muito segredo, você coloca o nome e sobrenome depois o usuário de login, esse nome deve ser único e caso apareça pessoas com o mesmo nome você pode usar várias estratégias para contorna isso, como inversor o nome e sobrenome ou usar o segundo sobrenome da pessoa.

Captura de tela de 2023-06-05 23-35-05

Aqui nessa tela você coloca a senhora do usuário, essa senhora deve ser uma senhora padrão para todo usuário novo, pois marcaremos a opção O usuário deve alterar a senha no próximo logon que é para o usuário ser obrigado a trocar a senhora no próximo login e peça para ele criar uma senhora que somente ele saiba, para maior segurança da empresa, e também porque cada usuário é responsável por sua conta tudo que ele fizer ficará resgistrado em seu nome.

⁇Lembre que a senhora deve conter os requisitos mínimos de segurança que é letras maiúsculas, minúsculas e números!

Captura de tela de 2023-06-05 23-35-28

Agora nessa tela é só finalizar clicando em Acabamento

Captura de tela de 2023-06-05 23-36-28

Após criado podemos clicar com o botão direito encima do usuário e depois em Propriedades

Captura de tela de 2023-06-05 23-39-37

Aqui vem todas as propriedades do usuário como:

Conta: inclui informações sobre o nome de usuário, senhora, status da conta (ativa ou desativada) e opções de bloqueio de conta.

Geral: fornece detalhes gerais sobre o usuário, como nome completo, nome de usuário, descrição e foto.

Endereço: contém informações de contato, como endereceço de rua, cidade, estado, CEP, país e outras informações de contato.

Telefones: inclui números de telefone, como telefone residencial, telefone comercial, celular e fax.

Organização: fornece detalhes sobre a organização à qual ou usuário pertinence, incluindo nome da empresa, departamento, cargo e gerente.

Conta: contém configurações adicionais relacionadas à conta do usuário, como a exigência de alteração de minha filha no próximo logon, minha esposa expira, minha casa não posso mudar a minha, etc.

Perfil: inclui informações de perfil do usuário, como massas iniciais, caminho do script de logon, unidade de mapeamento, configurações de diretiva de grupo, entre outros.

Membro de: mostra os grupos dos quais ou usuário é membro.

Captura de tela de 2023-06-05 23-39-43

Em Membro De vamos confirmar como permições do nosso usuário, nesse caso criei mais um usuário para ser o administrador do servidor. Para isso vamos em Adicionar

Captura de tela de 2023-06-06 16-27-40

Depois em Avançado

Captura de tela de 2023-06-06 16-35-13

Depois vamos clicar em Encontre Agora para listar todos os tipos de usuários, depois disso é só ir selecionando quais permiçoes quer dar a esse usuário.

image

No meu caso escolhi essas permiçons pois esse usuário será o administrador, antes de fechar clique em definir grupo primário para definir esse usuário como administrador de domínio, caso contrário ele não terá acesso a algumas configurações. Dessa maneira temos nosso usuário configurado.

Captura de tela de 2023-06-06 16-36-21

Agora vamos em Ferramentas depois em Grupo Gestão de Políticas de Grupo para configurarmos como políticas de grupos.

Captura de tela de 2023-06-06 16-38-02

Essa é a janela onde vamos fazer as configurações

image

Em Domínios > IFMA.ELVIS > Política de Domínio Padrão vamos clicar com o botão direito do mouse e logo após em Editar para editarmos as configurações padrão do nosso domínio.

Captura de tela de 2023-06-06 16-40-55

Aqui temos duas categorias principais que são as Configuração do Computador e como Configuração do Usuário como configurações de computador elas são aplicadas para as máquinas em si, independente do usuário que faz login na máquina a regra será aplicado para todos, já nas configurações de usuário, etc, essas são aplicadas ao usuário podendo cada usuário ter regras diferentes mesmo usando o mesmo computador por exemplo.

Existem muitas mas muitas configurações, podendo você escolher algo um programa disponível para o usuário utilizar até criar configurações extremas personalizadas para cada usuário ou grupo de usuários. Dito isso é mais uma configuração que você pode criar aqui.

Captura de tela de 2023-06-06 16-42-05

Em Configuração do Computador > Definições do Windows > Definições de Segurança > Política de Conta > Política de Senha Temos algumas configurações de controle de senhora, envio:

Aplicar histórico de senhas: Determinar o número de senhas anteriores que devem ser lembradas e impedir que os usuários escolham uma senhora que já foi usada recentemente.

Idade máxima da senha: Definir uma duração máxima de uma senhora antes que o sistema exija que o usuário a altere.

Idade mínima da senha: Definir uma duração mínima que uma senhora deve ser mantida antes que o usuário possa alterá-la-la novamente.

Comprimento mínimo da senha: Espectacular o numero mínimo de caracteres necessários para uma senhora.

A senha deve atender aos requisitos de complexidade: Exige que as senhas atendam a requisitos de complexidade, como a inclusão de letras maiúsculas, letras minúsculas, números e caracteres especiais.

Armazene senhas usando criptografia reversível: Determina se as senhas são armadas usando criptografia reversível. É recomendável gerenciar essa configuração desativada por motivos de segurança.

Captura de tela de 2023-06-06 16-48-54

Em A senha deve atender aos requisitos de complexidade vamos incapacitar por exemplo, nesse caso a senhora que o usuário tem que criar não preciso ter requisitos de complexidade podendo assim ele criar uma senhora que contenha somente letras ou somente números

Captura de tela de 2023-06-06 16-50-54

Captura de tela de 2023-06-06 16-51-01

Agora em Comprimento mínimo da senha

Captura de tela de 2023-06-06 16-51-14

Você define o tamanho mínimo da senhora seja de 4 dígitos, não é recomendado mas aqui é só um exemplo

Captura de tela de 2023-06-06 16-51-20

Após essa simples configuração, vamos criar uma configuração específica para o grupo de usuários Alunos, para isso vamos clicar com o botão direito do mouse encima da massa Alunos e depois clicar em Crie um GPO neste domínio e vincule-o aqui

Captura de tela de 2023-06-11 10-49-01

Vamos definir o nome da nossa configuração

Captura de tela de 2023-06-11 10-49-18

E pronto, agora vamos clicar com o botão direito do mouse encima da nossa configuração recém criada para podermos editar clicando em Editar

Captura de tela de 2023-06-11 10-49-24

Indo em Configuração do Computador > Políticas > Definições do Windows > Definições de Segurança > Políticas Locais > Opções de Segurança encontrarmos várias configurações e dentre elas a Logon interativo: Texto da mensagem para usuários que tentam fazer logon ou melhor dizendo Logon interativo: Texto da mensagem para usuários que tentam fazer logon. Essa configuração permite que você defina uma mensagem personalizada que será exibida aos usuários quando eles tentarem fazer login no sistema

image

Aqui é só marcar a caixinha e escrever o texto que deseje que apareça.

image

também podemos colocar um título a essa mensagem em Logon interativo: Título da mensagem para usuários que tentam fazer logon

Captura de tela de 2023-06-19 16-02-20

Aqui podemos ver nossas configurações criadas

Captura de tela de 2023-06-19 16-02-25

Aqui está um teste dessa pequena configuração que fazemos funcionar

image

Aqui temos mais uma configuração de exemplo que é para definir um papel de parece para os usuários, para marcar nela você vai em Configuração do Utilizador > Políticas > Modelos Administrativos > Ambiente de Trabalho > Ambiente de Trabalho depois você clica em Papel de Parede de Desktop

image

Aqui você clica em Ativar para habilitar o caminho da imagem, poder passar um caminho remoto, e o estilo em que a imagem fica por exemplo ao centro.

image

Estes foram apenas algums exemplos desssa configuração, e com ela termino essa trajetória, esperan que tenha gostado e caso queira ver meus projetos que fiz ou estou participando no momento é só acessar [Elvis Rodrigues Almeida](https://github.com/Elvis-Almeida)

Sobre
Janelas criando servidor

Recursos
[ Readme](https://github.com/Elvis-Almeida/Elvis-Almeida-Servidor-Windows#readme-ov-file)
[ Atividade](https://github.com/Elvis-Almeida/Elvis-Almeida-Servidor-Windows/activity)
Estrelas
[ 0 estrelas](https://github.com/Elvis-Almeida/Elvis-Almeida-Servidor-Windows/stargazers)
Vigilantes
[ 1 observando](https://github.com/Elvis-Almeida/Elvis-Almeida-Servidor-Windows/watchers)
Garfos
[ 0 garfos](https://github.com/Elvis-Almeida/Elvis-Almeida-Servidor-Windows/forks)
[Repositório de relatórios](https://github.com/contact/report-content?content_url=https%3A%2F%2Fgithub.com%2FElvis-Almeida%2FElvis-Almeida-Servidor-Windows&report=Elvis-Almeida+%28user%29)
[Lançamentos](https://github.com/Elvis-Almeida/Elvis-Almeida-Servidor-Windows/releases)
Não há lançamentos publicados
[Pacotes](https://github.com/users/Elvis-Almeida/packages?repo_name=Elvis-Almeida-Servidor-Windows)
Não há pacotes publicados
Rodapé
© 2024 GitHub, Inc.