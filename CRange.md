

# ataque rede móvel / SMS DoS

https://www.schneier.com/blog/archives/2005/10/sms_denialofser_1.html
http://www.nytimes.com/2005/10/05/technology/text-hackers-could-jam-cellphones-a-paper-says.html


To Kill a Centrifuge (definitve guide to Stuxnet)
https://www.langner.com/wp-content/uploads/2017/03/to-kill-a-centrifuge.pdf



# Empresa israelita Cyber Gym
Treino interno EDP + outras empresas do grupo e empresas externas (portuguesas e europeias)
O Cyber Range tem uma ocupação de 2 dias/semana (normalmente) mas pode ter mais em determinadas situações (wannacry).
Plataforma de formação e testes em cenários atualmente existentes e validação pré implementação de novas tecnologias. (smart meters, RTUs, PLC, HMI, etc)

# IT
Monitorização do SIEM
Monitorização e ajuste de regras do ArcSight 
Monitorização e ajuste de regras Symantec AV
Manutenção da plataforma de ticketing 
O chatbot da home page da empresa permitiu explorar uma XSS e aceder a dados de clientes
Plataforma de registo de pedidos/eventos partilhada entre todas as equipas (essencialmente para registo de atividade e avaliação futura)

# Transformação
Access point colocado numa sub-estação de transporte (srª da limpeza) permitiu aceder diretamente à rede interna e deligar o transporte/entrega de energa de energia a clientes
Acesso direto à rede interna da sub-estação permitiu interagir direta e facilmente com a OT sem necessidade de grande esforço.

# Produção
ataque a HMI alterando valores de leitura de sensores de temperatura. O valor máximo foi mudado para 0ºC o que provocou a paragem da turbina
valores de leitura/monitorização do HMI mantinham-se inalterados (leitura da temperatura instantânea interna e externa.) o threshold de temperatura máxima estava em menu específico não visível no primeiro ecrã


Ataques às workstations para alterar o funcionamento de leituras/atuações
Comunicação entre PI Server e workstations de controlo (sensores/atuadores) quando o normal seria sensor/atuador->workstation->PI Server->workstations->sensores/atuadores

Workstations
Anti-virus desatualizados 
firewall windows desligadas, outras em contexto - internet - errado

comunicação com servidor anti-virus indisponível (serviço parado no servidor)


