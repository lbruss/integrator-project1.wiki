# DIA 11 - Data: 01/06/2026

# 19. Objetivo do dia

O décimo primeiro dia do projeto foi focado na organização dos equipamentos, conclusão da instalação de ferramentas de monitoramento nos servidores Linux e continuidade dos ajustes finais da infraestrutura.

Também foi iniciado o processo de instalação de ferramentas administrativas no Windows Server, porém um problema crítico de acesso ao servidor foi identificado ao final das atividades.

---

**Organização da infraestrutura**

No início das atividades foi realizada novamente a organização física dos equipamentos utilizados no projeto.

Foram reorganizados:

- servidores;
- notebooks;
- switch;
- Access Point;
- cabeamento;
- monitores.

Objetivos:

- manter a organização do ambiente;
- facilitar a continuidade dos testes;
- preparar a infraestrutura para os ajustes finais.

---

**Formatação dos notebooks**

Foi decidido realizar a formatação dos dois notebooks utilizados no projeto.

Motivo:

- os softwares anteriormente instalados não seriam mais necessários;
- os notebooks seriam utilizados apenas para testes e demonstrações da infraestrutura;
- simplificação do ambiente das estações.

Resultado:

- notebooks formatados

---

**Linux Firewall — Netdata**

Foi concluída a instalação do Netdata no servidor Linux Firewall.

Objetivos:

- monitorar utilização de CPU;
- monitorar memória;
- monitorar tráfego de rede;
- acompanhar desempenho do gateway;
- facilitar diagnósticos futuros.

Resultado:

- Netdata instalado com sucesso

Com isso, ambos os servidores Linux passaram a possuir monitoramento através do Netdata.

---

**Windows Server — MySQL Workbench**

Foi iniciada a instalação do MySQL Workbench no Windows Server.

Objetivo:

- permitir administração do banco de dados;
- facilitar conexões com o servidor Linux MySQL/Tomcat;
- complementar as ferramentas administrativas da infraestrutura.

Durante o processo de configuração, foi identificado um problema inesperado no servidor.

---

**Problema de autenticação no Windows Server**

Após uma atualização do Windows Server, o sistema foi reiniciado normalmente.

Inicialmente:

- login realizado com sucesso

Entretanto, em uma tentativa posterior de acesso, o servidor passou a rejeitar a senha do usuário administrador.

Sintoma observado:

```
A senha está incorreta. Tente novamente.
````

Foram realizados diversos testes para validação do acesso, porém sem sucesso.

Impactos:

* impossibilidade de acessar o Active Directory;
* impossibilidade de acessar DNS e DHCP;
* impossibilidade de administrar o servidor.

Até o encerramento das atividades, a causa exata ainda não havia sido identificada.

---

**Possível ação corretiva**

Diante da impossibilidade de acesso ao Windows Server, surgiu a possibilidade de reinstalação completa do sistema operacional.

Essa decisão dependerá dos testes realizados nos próximos dias.

Status atual:

- Windows Server indisponível para administração

- diagnóstico ainda em andamento

- possível necessidade de formatação

---

**Encerramento do dia**

Ao final do dia:

Concluído:

- organização da infraestrutura
- formatação dos notebooks
- instalação do Netdata no Linux Firewall
- monitoramento ativo nos dois servidores Linux

Não concluído:

* instalação completa do Workbench no Windows Server;
* recuperação do acesso administrativo ao Windows Server.

Pendências:

* diagnóstico do problema de autenticação;
* possível reinstalação do Windows Server;
* validação dos serviços do domínio.

---

**Impacto técnico do dia**

O décimo primeiro dia marcou a conclusão da implantação do monitoramento nos servidores Linux, permitindo maior visibilidade da infraestrutura.

Por outro lado, surgiu um problema crítico relacionado ao acesso administrativo do Windows Server, que passou a ser a principal prioridade técnica para os próximos dias.

A continuidade do projeto dependerá da recuperação ou reconstrução do ambiente Windows Server.

---