# DIA 12 - Data: 02/06/2026

# 20. Objetivo do dia

O décimo segundo dia do projeto foi dedicado à reconstrução completa do ambiente Windows Server após a confirmação da impossibilidade de recuperação do acesso administrativo.

Também foram refeitas as configurações essenciais da infraestrutura Microsoft, garantindo a continuidade do projeto.

---

**Organização da infraestrutura**

No início das atividades foi realizada a organização dos equipamentos da infraestrutura.

Foram organizados:

- servidores;
- notebooks;
- switch;
- Access Point;
- cabeamento;
- monitores.

Objetivo:

- preparar o ambiente para reinstalação do Windows Server;
- facilitar a continuidade dos trabalhos;
- manter a infraestrutura organizada.

---

**Reinstalação do Windows Server**

Após os testes realizados nos dias anteriores, foi confirmada a impossibilidade de recuperação do acesso administrativo ao Windows Server.

Decisão tomada:

- reinstalação completa do sistema operacional.

Atividades realizadas:

- formatação do servidor;
- instalação do Windows Server;
- configuração inicial do ambiente;
- restauração dos serviços.

Resultado:

- Windows Server reinstalado com sucesso

---

**Novo domínio corporativo**

Durante a reconstrução do ambiente, foi definido um novo domínio para a infraestrutura.

Domínio anterior:

```
auto.tec
````

Novo domínio:

```
infra.tec
```

Esse domínio passou a ser o domínio oficial da infraestrutura após a reinstalação do servidor.

---

**Reconfiguração dos serviços**

Após a instalação do Windows Server, foram refeitas todas as configurações necessárias para funcionamento da infraestrutura.

Serviços configurados novamente:

* Active Directory;
* DNS;
* DHCP.

Também foram mantidas as mesmas configurações utilizadas anteriormente.

Configurações preservadas:

* faixas de IP;
* estrutura de usuários;
* grupos;
* compartilhamentos;
* pastas;
* permissões;
* serviços de rede.

Objetivo:

* reconstruir o ambiente sem alterar a arquitetura originalmente planejada.

Resultado:

- ambiente restaurado com sucesso

---

**Sites corporativos**

Também foram recriados os serviços web hospedados no Windows Server.

Sites restaurados:

**ConnectStar**

* site institucional da empresa.

**Abrir Chamado**

* portal de suporte técnico.

Resultado:

- websites restaurados com sucesso

---

**Windows Server — MySQL Workbench**

Após a reconstrução do ambiente, foi realizada a instalação do MySQL Workbench no Windows Server.

Objetivos:

* administração do banco de dados;
* testes de conectividade;
* integração com o servidor Linux MySQL/Tomcat.

Resultado:

- instalação concluída com sucesso

---

**Notebooks**

Também foi concluída a formatação dos notebooks utilizados no projeto.

Objetivos:

* manter ambiente limpo;
* remover softwares desnecessários;
* preparar as estações para demonstrações finais.

Resultado:

- notebooks formatados

---

**Encerramento do dia**

Ao final do dia:

Concluído:

- reinstalação completa do Windows Server
- criação do domínio infra.tec
- reconfiguração do Active Directory
- reconfiguração do DNS
- reconfiguração do DHCP
- restauração das pastas e compartilhamentos
- recriação dos websites
- instalação do Workbench no Windows Server
- formatação dos notebooks

Pendências:

* validação completa dos serviços do novo domínio;
* testes finais da infraestrutura;
* preparação para apresentação.

---

**Impacto técnico do dia**

O décimo segundo dia foi um dos mais importantes do projeto, pois permitiu recuperar completamente o ambiente Windows Server após a falha de autenticação identificada anteriormente.

Apesar da necessidade de reinstalação, toda a infraestrutura Microsoft foi reconstruída com sucesso, mantendo a arquitetura planejada e garantindo a continuidade do projeto.

Além disso, a mudança do domínio para **infra.tec** marcou a nova fase da infraestrutura, que passou a operar novamente de forma estável e funcional.

---
