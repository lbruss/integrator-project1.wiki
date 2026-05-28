# DIA 10 - Data 28/05/2026

# 18. Objetivo do dia

O décimo dia do projeto foi focado na continuidade da integração do servidor Linux de aplicação com ferramentas administrativas e de monitoramento, além da evolução da estrutura corporativa do Windows Server.

Também foram realizados novos testes no Linux Firewall e no Access Point.

---

**Organização da infraestrutura**

No início das atividades foi realizada novamente a organização física da infraestrutura.

Foram reorganizados:

- servidores;
- notebooks;
- switch;
- Access Point;
- cabeamento;
- monitores.

Objetivos:

- manter estabilidade do ambiente;
- facilitar continuidade dos testes;
- preparar infraestrutura para novas configurações.

---

**Aqui é recomendado colocar a imagem35 (infraestrutura organizada no início do dia).**

---

**Linux Aplicação — MySQL Workbench**

Foi realizada a configuração do MySQL Workbench para comunicação com o servidor Linux Debian de aplicação.

Servidor alvo:

- Linux Debian MySQL + Tomcat

Objetivo:

- gerenciamento visual do banco de dados;
- administração do MySQL;
- validação da conectividade do ambiente.

Resultado:

- configuração concluída com sucesso  
- comunicação com o banco validada  

Nesse momento, o servidor Linux de aplicação já possuía:

- Java;
- Apache Tomcat;
- MySQL;
- Netdata;
- integração com Workbench.

---

**Linux Aplicação — monitoramento**

Também foram realizados testes relacionados ao monitoramento do servidor Linux utilizando o Netdata.

Objetivos:

- acompanhar desempenho do servidor;
- monitorar CPU;
- monitorar memória;
- monitorar rede;
- validar funcionamento dos serviços.

Resultado:

- Netdata funcional no servidor Linux Aplicação

---

**Linux Firewall — instalação do Netdata**

Foi iniciada a instalação do Netdata no servidor Linux Firewall.

Objetivo:

- monitorar tráfego;
- monitorar desempenho da rede;
- acompanhar estabilidade do gateway;
- analisar utilização do firewall.

Entretanto, durante a instalação, foram identificados erros ainda não totalmente diagnosticados.

Situação observada:

```
Falha durante a instalação/configuração do Netdata no Linux Firewall.
````

A causa definitiva ainda não havia sido identificada ao final do dia.

---

**Access Point**

O Access Point permaneceu funcionando corretamente durante os testes realizados.

Resultado:

- conectividade wireless funcional
- acesso à internet funcional

Também foi observado que o servidor Linux de aplicação manteve estabilidade durante os testes de rede.

---

**Windows Server — mapeamento de pastas**

No Windows Server foi dada continuidade à estrutura corporativa do ambiente.

Atividades realizadas:

* mapeamento das pastas dos usuários;
* criação de scripts;
* organização dos compartilhamentos.

Objetivos:

* automatizar acesso às pastas;
* facilitar gerenciamento dos usuários;
* simular ambiente corporativo real;
* permitir integração com o domínio.

Essa etapa fortalece a proposta de gerenciamento centralizado da infraestrutura.

Resultado:

- pastas mapeadas
- scripts configurados

---

**Encerramento do dia**

Ao final do dia:

Concluído:

- configuração do Workbench no Linux Aplicação
- integração MySQL + Workbench funcional
- Netdata funcional no Linux Aplicação
- Access Point estável
- mapeamento das pastas dos usuários
- scripts configurados no Windows Server

Pendências:

* correção da instalação do Netdata no Linux Firewall;
* investigação dos erros do monitoramento no firewall.

---

**Impacto técnico do dia**

O décimo dia representou avanço importante na administração do ambiente corporativo e no monitoramento da infraestrutura.

Principais evoluções:

* integração do ambiente MySQL;
* consolidação do monitoramento Linux;
* evolução da automação do Windows Server;
* estabilidade maior do Access Point.

A infraestrutura se aproximou ainda mais do cenário corporativo planejado para apresentação final.

---