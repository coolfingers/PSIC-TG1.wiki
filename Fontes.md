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


