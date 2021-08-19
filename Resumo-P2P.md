Resumo

Com o avanço da tecnologia houve um aumento significativo no número de computadores, que são usados ​​em todos os lugares. Os arquivos são cada vez mais utilizados em formatos digitais e multimídia. Como qualquer Equipamento eletrônico, computadores podem apresentar defeitos, sejam devido ao uso indevido ou mau funcionamento em alguns de seus sistemas internos de software ou hardware. Essas falhas podem causar perda de informações importantes do utilizador. No entanto, apesar de saber disso, vários usuários não realizam a rotina de backup de seus arquivos. Tendo isto em mente, junto com a popularização das redes locais, uma ferramenta de backup, baseada na tecnologia Peer-to-Peer (P2P), foi proposta, sendo transparente ao usuário, que faz o aproveitamento da conectividade presente em vários equipamentos. Neste artigo foi proposto o protótipo da tal ferramenta, descrevendo os módulos, componentes e integração entre eles. Além disso, também foram abordados os conceitos de Sistemas Distribuídos, e os sistemas P2P. 
	Um sistema distribuído é aquele no qual os componentes interligados no computador em rede se comunicam e coordenam suas ações apenas trocando mensagens. Em sistemas distribuídos não importa a localização física dos computadores, pois funcionam pela conexão em rede dos aparelhos. Em sistemas distribuídos, os computadores possuem os recursos fisicamente encapsulados, permitindo o acesso a eles somente por alguma ferramenta de comunicação. Um dos desafios encontrado nos sistemas distribuídos é como os dados podem ser representados de diferentes formas no hardware ou no software. Nos sistemas Peer-to-Peer (P2P), em uma rede de nós semelhantes, dois ou mais computadores têm a capacidade de colaborarem uns com os outros, sem a necessidade de alguma coordenação central. Na topologia descentralizada, que será utilizada no projeto deste artigo, não existe nenhuma autoridade central, apenas os computadores individuais, que podem se comunicar e se conectarem com todos os outros computadores da rede. O maior exemplo desta topologia é a internet, que quando algum pacote trafega pela internet, as informações dentro deste pacote só dizem a cada computador para onde enviar o pacote.
	Para qualquer sistema distribuído aguentar uma variedade de computadores e redes, enquanto fornece uma visão única do sistema, a pilha de software é dividida em duas partes, o middleware (parte inferior) e a aplicação (parte superior). O middleware fornece uma variedade de facilidade de alto nível para os desenvolvedores, já que abstrai as características das máquinas e dos protocolos do desenvolvedor.
JXTA significa lado a lado, esse nome é dado já que JXTA caminha junto com os modelos mais conhecidos atualmente como Web e Cliente-Servidor, esse middleware são definidos como um conjunto de protocolos generalizados e abertos que permitem a todos os dispositivos conectados em rede a se comunicarem e colaborarem entre si, se tratando de um projeto de código aberto, desenvolvido por diversas pessoas.
Esse middlewares possuem alguns objetivos, são eles:
·         Independência de sistemas operacionais, de linguagem de programação.
·         Fornecer serviços de infraestrutura para aplicações P2P.
Assim, obtém-se o suporte a programação P2P para diversos e variados tipos de dispositivos com seus pacotes de padrões que suportam o P2P. Portanto, ele não é uma aplicação e também, não define que tipo de aplicações podem usar de suas utilizações não tendo limitações por linguagem de programação em sua implementação.
A modelagem desse middleware para programação é feita usando alguns poucos protocolos usados nos serviços JXTA. Podendo ser implementados por qualquer linguagem, permitindo a dispositivos heterogêneos(diferentes) se comunicarem com outro sistema P2P. Existem seis protocolos que trabalham para habilitar a descoberta, organização, monitoramento e comunicação entre os laços de um sistema, são eles:
·         Protocolos de consulta de nó, usado para enviar uma consulta a qualquer numero de outros nós e receber respostas dos mesmos.
·         Descoberta de nó, usado para propagar e descobrir conteúdo.
·         Protocolo de informação, sendo usado para obter status do nó
·         Protocolo de ligação, para criar uma comunicação entre os nós.
·         Roteamento, feito para encontrar uma rota de um nó até outro
·         E o encontro, usado para propagar mensagens de rede.
Esses protocolos tornam possível que um dado possa existir em uma rede P2P sem necessidade de um servidor central. Essa mesma comunicação, também pode existir em redes privadas, através de firewalls associados a um endereço IP, esse uso dos protocolos permitem os nós a:
·         propagarem o conteúdo que é disponibilizado
·         Descobrir conteúdo.
·         Criar e entrar em grupos públicos ou privados.
·         Ajudar o roteamento e envio de mensagem de forma transparente.
Anúncio:
            O Anuncio é a principal ferramenta que o protocolo JXTA usa para desenvolver um nó e informações de configurações disponíveis na rede, se trata de um arquivo que pode circular entre os nós usando um formato comum, esse formato é o XML, já que possui uma representação hierárquica facilmente expansível de informações que os nós precisam para operar corretamente dentro da rede JXTA.

Arquitetura JXTA:
          	Essa arquitetura é divida em 3 camadas, JXTA Aplications, services e core.
A camada core, é a mais baixa da arquitetura, sua responsabilidade é de manter conexão, gerenciamento e comunicação entre os protocolos. A camada service é a intermediária, que fornecem recursos de mais alto nível para usuário, como por exemplo, compartilhamento e busca de arquivos, eles fazem uso pesado de recursos de ligação fornecidos pelo núcleo que podem ser usados em sistemas P2P. Por ultimo, temos a camada de applications, é nela que o desenvolvedor desenvolve o sistema P2P para que possam ser usados em rede, seja em rede local ou internet, essa camada ajuda na criação de diversos tipos de aplicações, como armazenamento distribuído por exemplo.
Serviço de gerenciamento de conteúdo.
            O CMS habilita para um nó o compartilhamento de arquivos, podem ser de qualquer formato, foto, áudio, etc. Para manter a consistência com a especificação, é usado anúncios para oferecer informações relacionadas ao conteúdo que sera compartilhado pelo nó, e usa JXTA pipes para a transferência do conteúdo. Esses pipes ou canais de comunicações , são usados para receber requisições e conteúdos de outros nós; para cada instância do CMS é criado um pipe. Quando um nó solicita o download de um arquivo, uma mensagem é enviada ao nó especifico pelo conteúdo do anuncio recebido, toda essa comunicação é realizada pelos protocolos JXTA.
Ferramenta de backup:

Dois grandes módulos dividem a ferramenta de backup, o módulo de configuração foi desenvolvido para permitir que o backup seja compatível com o sistema operacional que ele será executado, e é responsável por gerar um arquivo XML que será utilizado pelo módulo de backup, já função do módulo backup é primeiramente verificar se há arquivos anteriores nos arquivos de configuração, fazendo com o que toda vez que o módulo é iniciado, os arquivos de informação de conexão e de informações locais sejam recriados. Todo módulo em execução mantém um servidor e um nó local, onde o servidor pode receber tanto conexões do dó local quanto de nós remotos.
O módulo de backup também pode fazer a publicação dos arquivos por meio do CMS, e o controle de integridade do arquivo utilizando uma assinatura hash. 
Quando os arquivos locais são publicados, uma  requisição de arquivos remotos é enviada aos parceiros da ferramenta, os anúncios são analisados para verificar a existência de arquivos remotos, para cada arquivo encontrado é feito a varredura no repositório local, caso não sendo encontrado um arquivo correspondente, ele é solicitado a o nó remoto para download, caso seja encontrado no repositório local um arquivo com o mesmo nome, é feita outra verificação para saber se os arquivos são idênticos ou não, se for, não é necessário fazer uma requisição de download do arquivo ao nó remoto, mas se os nomes dos arquivos forem iguais, porém as assinaturas diferentes,  o conteúdo do arquivo remoto pode ter sido modificado, necessitando de um novo download.
Após a requisição do download é feito o controle da transmissão do arquivo por meio de threads, que é responsável por fazer a transmissão do arquivo de forma fragmentada. Somente após o término da cópia dos arquivos é realizada a publicação dos arquivos locais e a busca de arquivos remotos.

Referências bibliográficas:

BARCELOS, M. P.; GASPARY, L. P.
Fundamentos, tecnologias e tendências rumo
a redes P2P seguras. In: BREITMAN, K.;
ANIDO, R. Atualizações em informática. Rio
de Janeiro: PUC-Rio , SBC, 2006.
BROOKSHIER, D. et al. JXTA: Java P2P
Programming. Indianapolis: Sams Publ.,
2002.
COULOURIS, G. Sistemas distribuídos:
conceitos e projeto. São Paulo: Pearson
Education, 2007. v.4.
DEVMEDIA. JXTA – Parte II. 2015. Disponível

em: <http://www.devmedia.com.br/jxta-
parte-ii/6054>. Acesso em: 19 jun. 2015.

FLENNER, R. et al. Java P2P Unleashed.
Indianapolis: Sams Publ., 2002.
GRADECKI, J. D. Mastering JXTA: building java
peer-to-peer applications. John Wiley &
Sons, 2002.
STEINMETZ, R.; WEHRLE, K. Peer-to-peer
systems and applications. Berlin: Springer,
2005. https://doi.org/10.1007/11530657
SCHODER, D.; FISCHBACH, K. Peer-to-peer
prospects. Communications of the ACM,
v.46. n.2, p.27–29, 2003.
https://doi.org/10.1145/606272.606294
TAYLOR, I. J. From P2P to web services and
grids – peers in a client/server world. Unites
States: Springer, 2005.


