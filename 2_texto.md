PSIC - Grupo 1 

Título(s) do Trabalho: Operação Manual - Estudo do malware Industroyer/Crashoverride

Resumo:

No âmbito do trabalho de grupo da Unidade Curricular Proteção de Sistemas e Infraestruturas Críticas, propomo-nos estudar o mais recente ataque à rede elétrica da Ucrânia em Dezembro de 2016. Este ataque reveste-se de vários pontos de interesse começando pelo facto de ser o segundo ocorrido no mesmo país, na mesma altura do ano - época de Natal. Outro aspeto interessante está relacionado com a modularidade do mesmo. Nos ambientes de controlo e automação industrial SCADA, as vulnerabilidades estão normalmente associadas a cada fabricante/tipo de dispositivo/protocolo. Por este motivo, os ataques a este tipo de infraestrutura registados até à data, foram desenvolvidos com um alvo/fabricante bem definido, não afetando equipamentos com a mesma funcionalidade, de outra marca ou fabricante, noutro contexto.
Na sequência da análise ao incidente por especialistas de várias origens, incluindo Norte Americanos, identificou-se pela primeira vez, que o código do malware usado é modular. Esta modularidade representa a possibilidade de reutilização de código malicioso em ambientes com infraestruturas de Operational Technology (OT) de diferentes fabricantes. O facto deste ataque ter sido desenvolvido de forma a permitir a utilização dinâmica de módulos desenvolvidos para comprometer dispositivos de diferentes fabricantes leva a que, com o mesmo esforço, seja possível abranger mais dispositivos, infraestruturas e no limite criar maiores disrupções.
Se até aqui cada ataque tinha que ser desenvolvido especificamente para uma infraestrutura/fabricante, a partir da descoberta deste ataque percebe-se que é possível que o código malicioso central tenha capacidade de não só identificar o ambiente de OT em que está a ser executado, como de adaptar o ataque ao contexto identificado.


Fontes

'CRASH OVERRIDE': THE MALWARE THAT TOOK DOWN A POWER GRID
https://www.wired.com/story/crash-override-malware/


US-CERT CrashOverride Malware
https://www.us-cert.gov/ncas/alerts/TA17-163A


Found: “Crash Override” malware that triggered Ukrainian power outage
https://arstechnica.com/information-technology/2017/06/crash-override-malware-may-sabotage-electric-grids-but-its-no-stuxnet/

CRASHOVERRIDE Analysis of the Threat to Electric Grid Operations
https://dragos.com/blog/crashoverride/CrashOverride-01.pdf


Why the Ukraine power grid attacks should raise alarm
http://www.csoonline.com/article/3177209/security/why-the-ukraine-power-grid-attacks-should-raise-alarm.html


CYBER ATTACKS ON THE UKRAINIAN GRID: WHAT YOU SHOULD KNOW
https://www.fireeye.com/content/dam/fireeye-www/global/en/solutions/pdfs/fe-cyber-attacks-ukrainian-grid.pdf


ESET - Win32/Industroyer 
Dragos - ChrashOverride

Enquadramento 

Decorrente de profundas divergências com a vizinha Rússia, a Ucrânia considera-se perante uma guerra híbrida em que, não só tem sido atacada da forma 
convencional numa guerra, como também tem sido alvo de diversos ataques prepeterados atraves do ciberespaço. Neste âmbito, alvos têm sido múltiplos,
sendo o objetivo descredibilizar o governo, desestabilizar a sociedade e passar a sensação de que não há condições para investimento externo na 
Ucrânia.
No fundo a Rússia está a tentar criar a sensação de que a Ucrânia é um estado falhado e, na prática, as ações levadas a cabo têm tido sucesso.
(fonte: Greenberg A., Wired.com disponível em: http://www.npr.org/2017/06/22/533951389/experts-suspect-russia-is-using-ukraine-as-a-cyberwar-testing-ground)
Os ataques à rede elétrica Ucraniana representam o culminar dos ataques cibernéticos de que a Ucrânia tem sido alvo. Sendo a rede elétrica uma 
infraestrutura crítica em qulquer país, torna-se igualmente crítico perceber o melhor possível de que forma são levados a cabo e de que forma podem
ser mitigados.


# A arquitetura de uma rede elétrica

De uma forma global e generalista, uma rede elétrica está normalmente sub-dividida em três componentes: produção, transporte e distribuição; todas elas são interdependentes no que 
respeita à capacidade de entregar energia elétrica ao cliente final.
Desde a produção, a energia percorre longas distâncias inicialmente em alta tensão sendo posteriormente transformada em baixa tensão nas estações de 
distribuição para os clientes finais. O elevado número e multiplicidade de fontes de produção de energia elétrica (hidroelétrica, carvão, eólica, solar,
térmica, etc.) e a dispersão geográfica implicam uma elevada robustez da rede elétrica. A dispersão, complexidade e criticidade de uma rede elétrica, depende
de um sistema de Supervisory Control and Data Acquisition (SCADA). Por sua vez, as sub-estações de produção e distribuição intermédias possuem também os
seus próprios sistemas SCADA para gerir a sua parte da infraestrutura adaptado-se às condições de fornecimento e necessidades dos clientes em cada momento.

De uma forma geral, as redes elétricas alinham globalmente por uma arquitetura de implementação e gestão em tudo similar à descrita no parágrafo
anterior.
Por norma todas usam Unidades Terminais Remotas (iniciais em inglês RTU) para controlar disjuntores e Interfaces Homem Máquina (sigla em ingles HMI) 
como forma de interação entre operadores Humanos e equipamentos. A ativação ou desativação dos disjuntores de forma aleatória (à margem das necessidades ) provoca a necessidade de reajuste das condições de 
carga da sub-estação da e/ou para a rede elétrica.
Para o efeito são usados protocolos de rede baseados em TCP como IEC 101, IEC 104 maioritariamente na Europa, pate da Ásia e Médio Oriente. No caso 
da América do Norte o protocolo usado é maioritariamente o Distributed Network Protocol (DNP3). De uma forma geral, todos os protocolos têm como objetivo
possibilitar o cotrolo de equipamento físico através de RTU, Programmable Logic Controllers (PLC) e outros equipamentos terminais, através de HMIs.
No universo de equipamentos controláveis nas redes elétricas há ainda os Intelligent Electronic Devices (IED) que são dispositivos que incorporam 
microcontroladores desenvolvidos com objetivos específicos. 
(7)

- Incluir Imagem: E-ISAC_SANS_Ukraine_DUC_18Mar2016 Figure 1: Electric System Overview

Tendo sido um ataque à componete de "Transporte" da rede elétrica, é importante contextualizar de forma sucinta de que forma opera e como pode ser
alterado o seu normal funcionamento. As sub-estações têm a capacidade de gerir o fluxo de energia nas várias linhas de transmissão controlando quando e como
entra ou sai energia da sub-estação. Para o efeito, há disjuntores que são fechados ou abertos conforme necessário. Tratando-se de circuitos elétricos,
a abertura de um disjuntor representa a interrupção do fluxo de energia; o fecho de um disjuntor representa a ativação do fluxo de energia elétrica.
Esta terminologia pode no entanto causar alguma confusão em pessoas que operam no contexto das redes e tecnologias de informação, uma vez que é 
inverso ao usado em regras de acesso, em que: "fechar" significa bloquear ou impedir e "abrir" representa conceder ou permitir acesso. Faz parte da
própria infraestrutura a existência de mecanismos, normalmente uma rede de comunicação entre sistemas centrais e sub-estações (rede IT), que permite a 
monitorização e gestão dos fluxos de energia em toda a rede elétrica. Embora cada sub-estação tenha a capacidade de se auto-ajustar (ligar e/ou desligar disjuntores) às solicitações que lhe são 
colocadas por toda a rede (clientes finais ou outras-sub-estações), há sempre a possibilidade de serem controladas remotamente por operadores através da rede de IT.
Embora arquitetualmente e funcionalmente o funcionamento seja muito similar globalmente, há aspetos chave que diferem de sub-estação em sub-estação,
como por exemplo a marca e modelo dos equipamentos RTU, HMI, rede IT incluindo políticas de rede e firewall.


# O Ataque

Em Dezembro de 2016 a Ucrania foi uma vez mais alvo de ataques ciberneticos. O ponto crítico ocorreu no dia 17 quando pouco após das zero horas, a
sub-estação de Pivnichna  foi desativada colocando às escuras cerca de um quinto da população da capital, Kiev, durante uma hora.

Na sequência da análise feita posteriormente, sabe-se agora que o ataque poderia ter sido mais grave e duradouro (Marina Krotofil, security researcher
for Honeywell Industrial Cyber Security Labs, told Motherboard). No entanto essa não era a intenção dos atacantes. O objetivo foi aparentemente apenas
uma demonstração de capacidades.
Este último ataque usou muitas das mesmas ferramentas usadas no ataque do ano anterior (Dez. 2015), incluindo a mesma Framework, identificada como
Black Energy e a ferramenta para eliminação completa de dados Kill-Disk.

A infiltração do malware (Industroyer/CrashOverRide) terá sido resultado de uma vasta campanha de spear phishing direcionada a organizações estatais em 
Julho de 2016 que permitiu meses de reconhecimento camuflado antes do ataque propriamente dito em 17 de Dezembro de 2016.

A monitorizaçõa dos sistemas infectados permitiu aos atacantes a captura de palavras-passe de acesso a servidores e estações de trabalho de controlo da rede elétrica 
e, consequente, criação de malware especificamente concebido para os sistemas alvo.
 
Não sendo possível atribuir definitivamente o ataque à Rússia, também não é possível descartar completamente esta possibilidade.
Este aspeto, embora relevante a outros níveis (judiciais, políticos ou militares), a atribuição do ataque não é relevante quando o objetivo é entender
de que forma foi posto em prática, a motivação e capacidades do atacante e as falhas ou velnerabilidades que explorou. Apenas com esta informação será
identificar e desenvolver estatégias de mitigação.
A motivação e sofisticação deste ataque identifica um atacante com recursos e bem estruturado, usando várias táticas e técnicas para se adaptar aos
mecanismos de defesa e ambiente tecnológico dos alvos atingidos.





# Arquitetura do ChrashOverride

O malware crashoverride representa uma framework (elaborar nota sobre framework) composta por um backdor, um executor (carrega malware específico) e 
vários módulos de suporte e execução do malware.

A particularidade que distingue o malware Crashoverride/Industroier de todos os ataques a infraestruturas críticas conhecidos previamente, é o facto 
deste ter a capacidade de identificar o contexto de Operational Technology (OT) em que está a ser executado e carregar o(s) módulo(s) adequados para 
levar a cabo as ações pretendidas, perante os equipamentos aos quais está exposto.

Para além dos módulos que permitem a interação direta com equipamentos que usam os protocolos IEC 101, IEC 104, IEC 61850 e OPC DA (Nota: OLE for 
Process Control Data Access), o malware inclui ainda uma ferramenta para eliminação de dados (DataWiper) com o objetivo de camuflar a sua execução,
prevenir que seja facilmente detetado e persistência da execução do mesmo entre reinícios do sistema. Por fim inclui uma componente cujo objetivo é 
eliminar os vestígios do proprio malware após conclusão das operações designadas.

A arquitetura de alto nível dos vários sistemas e interações entre si, estão resumidos na Figura ## (Fonte: https://www.welivesecurity.com/2017/06/12/industroyer-biggest-threat-industrial-control-systems-since-stuxnet/) 





## O backdor

O componente principal do malware é o backdor que permite o controlo remoto do computador infectado por parte dos atacantes e, por sua vez, a execução
dos restantes componentes do malware.

O fator que distingue o CrashOverride de todos os malware de ataque a Infraestruturas Críticas (I.C.) é, na prática, a possibilidade de execução de 
módulos capazes de contatar diretamente com os sistemas de controlo da infraestrutura, interruptores, disjuntores, etc.

Na Figura ## apresenta-se a arquitetura simplificada dos componentes do Crashoverride (Fonte: ESE_Win32 Industroier Figure 1. Simplified schematic of Win32/Industroyer components)

A partir das amostras do malware recolhidas pelo fabricante de software de segurança ESET, foram identificados módulos para o protocolo IEC 101, IEC 104,
IEC 61850, OPC DA e um módulo de eliminação de dados. Adicionalmente foi também detetada uma ferramenta que permite executar um ataque do tipo Denial of Service (DoS)
a uma família específica de relés de proteção da gama Siemens SIPROTEC (http://w3.siemens.com/smartgrid/global/en/products-systems-solutions/protection/pages/overview.aspx).


# As capacidades do malware

- comunicação direta com equipamentos de Operation Technologu como RTU, HMI IEC, etc., o que permite atuar diretamente sobre os equipamentos de gestão
da sub-estação, ao contrário da metodologia usada no prévio ataque (Dezembro 2015) em que foi usado o malware BlackEnergy (Fonte: ) 
Em Dezembro de 2015, com o BlackEnergy, o atacante teve acesso direto aos postos dos operadores e, interceptando o ecrã, rato e teclado do operador,
realizou, como se se tratasse do operador legítimo, as operações pretendidas. Embora o ataque tenha tido sucesso, a paritr do momento que foi detetado 
pelos operadores, foi acionado o alarme de que algo estava mal e os computadores poderiam ter sido desligados da rede na tentativa de minimizar as 
consequências.


- comunicação com o atacante - servidores de comando e controlo - baseados na rede TOR para garantir a anonimização do atacante. Adicionalmente, optando
por comunicações fora do horário normal de trabalho, ajuda a diminuir a possibilidade de deteção de atividade "anormal".

- Camuflagem da aplicação Notepad (bloco de notas em Portugues) através de um backdoor adicional cujo objetvo é repor o acesso à rede alvo, caso o 
backdoor principal seja detetado e/ou desativado por sistemas anti-malware existentes.

- Um módulo DataWiper, concebido para eliminar ficheiros e chaves de registo do windows essenciais ao correto funcionamento sistema afetado, garante a
impossibilidade de arranque do sistema e dificuldade de recuperação do sistema. 

- É interessante notar a existência de um analisador de rede (port-scanner) desenvolvido pelo atacante para identificar computadores potencialmente 
interessantes na rede atacada. Noutros ataques, quando há a necessidade ou vontade de analisar a rede atacada, é comum que seja incluída uma ferramenta
de análise de rede desenvolvido por terceiros, ou seja não há a preocupação nem investimentode tempo no desenvolvimento de algo que já existe, muitas 
vezes gratuitamente.
 
- Uma componente que, na prática permite realizar ataques de negação de serviço (DoS). Este, explora específicamente uma vulnerabilidade (CVE-2015-5374 - https://ics-cert.us-cert.gov/advisories/ICSA-15-202-01) 
existente nos dispositivos de proteção Siemens SIPROTEC. A exploração desta vulnerabilidade tem como objetivo desabilitar a capacidade de resposta destes
dispositivos de segurança. Por sua vez, tratando-se de dispositivos de proteção de sobrecarga da rede elétrica, torná-los incapazes de desempenhar 
as suas funções adequadamente, pode causar danos físicos em cabos de alta-tensão e/ou outros equipamentos físicos da rede elétrica.





Da análise ao malware, é imporantente constatar que os módulos analisados têm configurado manualmente um servidor proxy localizado na rede local o 
que significa que foi preparado para ser executado numa rede específica. Sendo um servidor proxy diferente de entidade para entidade, para uma 
configuração do malware independente do ambiente/entidade a atacar, tem que ser uma variável configurada dinamicamente em cada ambiente. Muitas vezes mesmo na mesma
entidade, há configurações de proxy diferentes consoante a rede de origem, localização geográfica, tipo de acesso (IT/OT), etc.
A comunicação do malware com os sistemas de Comando e Controlo (C2) do atacante é feita para servidores localizados na rede TOR. (TOR)








Conclusão

O ataque à rede elétrica Ucraniana em Dezembro de 2016 gerou menos atenção do que o do ano anterior. Se em 2015 o ataque foi dirigido 
à componenete de distribuição da rede elétrica (afetando diretamente a distribuição de energia aos clientes finais), em 2016 com o 
CrashOverride/Industroyer, o alvo foram as sub-estações de transporte de energia, ou seja, o nível anterior ao da distribuição.
Adicionalmente, este ataque alterou de forma significativa o paradigma de conceção e desenvolvimento de ataques a infraestruturas críticas como uma
rede elétrica pela capacidade de persistência nos sistemas infectados mesmo após eventual detecção, a modularidade e cpacidade de contacto direto 
com os equipamentos de O.T. e o conhecimento altamente espcializado que demonstra.
A flexibilidade criada pela estrutura modular do malware que, com módulos específicos para comunicação direta com os dispositivos, a produção de efeitos
de negação de serviço, eliminação do rasto e inutilização de sistemas informáticos, aumentam o potencial de re-utilização deste malware como nuca antes tinha 
acontecido. 

Fonte: https://www.welivesecurity.com/2017/06/12/industroyer-biggest-threat-industrial-control-systems-since-stuxnet/
Fonte GitHub: https://github.com/eset/malware-ioc/tree/master/industroyer


Um fator que contribui para a perigosidade deste ataque reside no facto de que usa os protocolos da forma para a qual foram desenhados. O problema é 
que estes protocolos foram concebidos há décadas atrás e na altura, os sistemas industriais eram concebidos para estarem isolados de qualquer outra
rede (rede corporativa, Internet, etc.).

Consideramos que o conhecimento das ameaças e vulnerabilidades são a base da capacitação e desenvolvimento de capacidades de cibersugurança. A
principal motivação para o desenvolvimento deste trabalho foi não só a aprendizagem própria como também a produção de um documento com a visão
global e acessível desta forma de ataque a infraestruturas críticas.

Não sendo um ataque de exploração de vulnerabilidades técnicas, não é possível corrigir o sistema ou desenvolver uma alternativa que o elimine.
Tal como em todos os mecanismos de defesa, também neste caso, o fator humano é que deve ser desenvolvido e capacitado com o objetivo de promover
uma defesa real e efetiva dos sistemas de controlo industrial.









