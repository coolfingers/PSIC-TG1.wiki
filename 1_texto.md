Industroier / Crash Override 


Resumo
Tanscrever na integra o resumo sobre o tema e sua relevância no contexto atual.
Fazer os ajustes necessários, acrescentando/editando com informação relevante no final do documento.

Em dezembro de 2016, mais precisamente no dia #####, a Ucrania foi uma vez mais alvo de um ciber ataque à sua rede elétrica. Embora o resultado tenha 
persistido apenas uma hora, é perturbador constatar que foi o segundo ataque do mesmo tipo, em anos consecutivos e que, na prática, é possível alguém 
consiga interferir na privacidade de cidadãos em suas casas, na capacidade de realização de negócios ou prestação de serviços de emergência, à 
distância e sem autorização.

Importa contextualizar que o ambiente tecnológico da rede elétrica Ucraniana tinha, na sequência do ataque do ano anterior (Dezembro de 2015) como 
extremamente bem protegida em questões de segurança (com múltiplas firewalls de vários fabricantes, registos extensos de atividade em PCs, Servidores
e rede) (fonte:  ##)

Este ataque subsequentemente identificado como CrashOverride é, na prática, um software malicioso altamente sofisticado por ter sido desenvolvido para 
atuar de forma completamente automatizada em redes elétricas. O mesmo ataque poderia ter sido usado para atacar outras empresas do mesmo ramo ou até 
mesmo empresas fora da Ucrania. Para o efeito, este malware contempla um conjunto de componentes que, sendo modulares, podem ser adaptados de forma 
serem compatíveis com as redes elétricas de outros países Europeus ou até mesmo dos Estados Unidos. Significa este facto que, quem quer que tenha 
desenvolvido este malware, teve como objetivo que fosse uma ciber-arma adaptável, reutilizável e capaz de evoluir para que provavelmente seja usado 
múltiplas vezes.

Capacidades do CrashOverride
O CrashOverride é um malware que, até ao momento, foi usado para desligar uma rede elétrica. Esta ação é levada a cabo "desligando" a rede através do 
acionamento dos sistemas de controlo remoto. A resolução deste problema passou pela deslocação de equipas às sub-estações afetadas e ligá-las 
manualmente, sobrepondo-se este comando à instrução anterior executada remotamente. No entanto, da análise posterior ao malware, foi identificada a
possibilidade ataque a um equipamento (Siemens), cuja função é detetar a sobrecarga das linhas elétricas e desligá-las para proteger a rede.
Este malware tem aparentemente a capacidade de explorar uma vulnerabilidade existente neste sistema de proteção, o que na prática significa que a rede 
ou parte dos seus componentes podem mesmo ser danificados por sobrecarga. A danificação de equipamentos pode destruir os transformadores que compõem 
ability rede elétrica central.











negócios  Desta vez, posteriormente 
identificado por Industroier / Crash Override pelas empresas de soluções de sugurança, teve como objetivo a paralização da rede elétrica Ucraniana.
 
"" (journalist Andy Greenberg, writes that for the past three years ... many cybersecurity experts believe Russia is using Ukraine as a cyber-war 
testing ground, a way to perfect attacks that could be directed against the U.S. This is the subject of Greenberg's July cover story for Wired 
Magazine titled "Lights Out: How An Entire Nation Became Russia's Test Lab For Cyberwar. ""




Fontes (2017)
https://www.wired.com/story/russian-hackers-attack-ukraine/ (20/06/2017)
https://www.wired.com/story/crash-override-malware/ (12/06/2017)
https://motherboard.vice.com/en_us/article/bmvkn4/ukrainian-power-station-hacking-december-2016-report
https://arstechnica.com/information-technology/2017/06/crash-override-malware-may-sabotage-electric-grids-but-its-no-stuxnet/
http://www.npr.org/2017/06/22/533951389/experts-suspect-russia-is-using-ukraine-as-a-cyberwar-testing-ground


https://packetstormsecurity.com/news/tags/scada
https://motherboard.vice.com/en_us/article/bmvkn4/ukrainian-power-station-hacking-december-2016-report
https://www.digitalbond.com/blog/2017/07/19/unsolicited-response-podcast-with-rob-lee/
https://www.infosecurity-magazine.com/scada-security/
https://www.wired.com/story/crash-override-malware/



evolução de ataques que parecem testar a capacidade de defesa e ataque massivas




# Introduction:
The introduction section of the technical report is intended to be an initial inventory of:

    Personnel involved in the testing from both the Client and Penetration Testing Team
    Contact information
    Assets involved in testing
    Objectives of Test
    Scope of Test
    Strength of Test
    Approach
    Threat/Grading Structure 

This section should be a reference for the specific resources involved in the testing and the overall technical scope of the test.

# Information Gathering:
Intelligence gathering and information assessment are the foundations of a good penetration test. The more informed the tester is about the environment, the better the results of the test will be. In this section, a number of items should be written up to show the CLIENT the extent of public and private information available through the execution of the Intelligence gathering phase of PTES. At a minimum, the results identified should be presented in 4 basic categories:

# Passive Intelligence:
Intelligence gathered from indirect analysis such as DNS,Google dorking for IP/infrastructure related information. This section will focus on the techniques used to profile the technology in the CLIENT environment WITHOUT sending any traffic directly to the assets.

# Active Intelligence:
This section will show the methods and results of tasks such as infrastructure mapping, port scanning, and architecture assessment and other foot printing activities. This section will focus on the techniques used to profile the technology in the CLIENT environment by sending traffic DIRECTLY to the assets.

# Corporate Intelligence:
Information about the structure of the organization, business units, market share, vertical, and other corporate functions should be mapped to both business process and the previously identified physical assets being tested.

# Personnel Intelligence:
Any and all information found during the intelligence collection phase which maps users to the CLIENT organization. This section should show the techniques used to harvest intelligence such as public/private employee depots, mail repositories, org charts and other items leading to the connection of employee/company.

# Vulnerability Assessment:
Vulnerability assessment is the act of identifying the POTENTIAL vulnerabilities which exist in a TEST and the threat classification of each threat. In this section, a definition of the methods used to identify the vulnerability as well as the evidence/classification of the vulnerability should be present. In addition this section should include:

    Vulnerability Classification Levels
    Technical Vulnerabilities
        OSI Layer Vulns
        Scanner Found
        Manually identified
        Overall Exposure 
    Logical Vulnerabilities
        NON OSI Vuln
        Type of vuln
        How/Where it is found
        Exposure 
    Summary of Results

# Exploitation/ Vulnerability Confirmation:
Exploitation or Vulnerability confirmation is the act of triggering the vulnerabilities identified in the previous sections to gain a specified level of access to the target asset. This section should review, in detail, all of the steps taken to confirm the defined vulnerability as well as the following:

    Exploitation Timeline
    Targets selected for Exploitation
    Exploitation Activities
        Directed Attack
            Target Hosts unable to be Exploited
            Target Hosts able to be Exploited
                Individual Host Information
                Attacks conducted
                Attacks Successful
                Level of access Granted +escalation path
                Remediation
                    Link to Vuln section reference
                    Additional Mitigating technique
                    Compensating control suggestion 
    Indirect Attack
        Phishing
            Timeline/details of attack
            Targets identified
            Success/Fail ratio
            Level of access granted
        Clientside
            Timeline/details of attack
            Targets identified
            Success/Fail ratio
            Level of access granted 
        Browser Side
            Timeline/details of attack
            Targets identified
            Success/Fail ratio
            Level of access granted

# Post Exploitation:
One of the most critical items in all testing is the connection to ACTUAL impact on the CLIENT being tested. While the sections above relay the technical nature of the vulnerability and the ability to successfully take advantage of the flaw, the Post Exploitation section should tie the ability of exploitation to the actual risk to the business. In this area the following items should be evidenced through the use of screenshots, rich content retrieval, and examples of real world privileged user access:

    Privilege Escalation path
        Technique used 
    Acquisition of Critical Information Defined by client
    Value of information
    Access to core business systems
    Access to compliance protected data sets
    Additional Information/Systems Accessed
    Ability of persistence
    Ability for exfiltration
    Countermeasure Effectiveness

        This section should cover the effectiveness of countermeasures that are in place on the systems in scope. It should include sections on both active (proactive) and passive (reactive) countermeasures, as well as detailed information on any incident response activities triggered during the testing phase. A listing of countermeasures that were effective in resisting assessment activities will help the CLIENT better tune detection systems and processes to handle future intrusion attempts.

        Detection Capability
            FW/WAF/IDS/IPS
            Human
            DLP
            Log 
        Response & effectiveness

# Risk/Exposure:
Once the direct impact to the business is qualified through the evidence existing in the vulnerability, exploitation and post exploitation sections, the risk quantification can be conducted. In this section the results above are combined with the risk values, information criticality, corporate valuation, and derived business impact from the pre engagement section. This will give the CLIENT the ability to identify, visualize and monetize the vulnerabilities found throughout the testing and effectively weight their resolution against the CLIENTS business objectives. This section will cover the business risk in the following subsections:

    Evaluate incident frequency
        probable event frequency
        estimate threat capability (from 3 - threat modeling)
        Estimate controls strength (6)
        Compound vulnerability (5)
        Level of skill required
        Level of access required 
    Estimate loss magnitude per incident
        Primary loss
        Secondary loss
        Identify risk root cause analysis
            Root Cause is never a patch
            Identify Failed Processes 
    Derive Risk
        Threat
        Vulnerability
        Overlap

# Conclusion:
Final overview of the test. It is suggested that this section echo portions of the overall test as well as support the growth of the CLIENT security posture. It should end on a positive note with the support and guidance to enable progress in the security program and a regimen of testing/security activity in the future to come. 



