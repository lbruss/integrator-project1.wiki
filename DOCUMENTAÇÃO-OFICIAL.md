# Infraestrutura Corporativa AutoLock

**Projeto desenvolvido na disciplina de Projeto Integrador do Curso Técnico em Informática do SENAC.**

**Empresa Prestadora de Serviços:** ConnectStar

**Empresa Cliente:** Synccode

**Sistema:** AutoLock

**Líder do Projeto:** Bruss Loza

**Período de Desenvolvimento:** 15/05/2026 a 03/06/2026

---

# 1. Objetivo

O objetivo deste projeto foi desenvolver uma infraestrutura corporativa completa para atender as necessidades da empresa Synccode e fornecer suporte ao sistema AutoLock.

A proposta consistiu na implementação de um ambiente corporativo contendo:

* servidor Windows;
* servidores Linux;
* firewall;
* banco de dados;
* servidor de aplicação;
* autenticação centralizada;
* monitoramento;
* conectividade cabeada e wireless.

Além da infraestrutura física, também foi realizada a documentação técnica do projeto e a modelagem da rede utilizando Cisco Packet Tracer.

---

# 2. Sobre a ConnectStar

A ConnectStar é uma empresa especializada em infraestrutura de tecnologia da informação.

Seus serviços incluem:

* manutenção de computadores;
* administração de servidores;
* implantação de redes corporativas;
* suporte técnico;
* segurança de rede;
* monitoramento de ambientes computacionais.

A ConnectStar foi responsável por projetar, implementar e documentar toda a infraestrutura necessária para suportar o ambiente corporativo da empresa cliente.

---

# 3. Sobre a Synccode

A Synccode representa a empresa cliente deste projeto.

A empresa foi responsável pelo desenvolvimento do sistema AutoLock e necessitava de uma infraestrutura capaz de fornecer:

* autenticação de usuários;
* acesso à internet;
* banco de dados;
* servidor de aplicação;
* gerenciamento centralizado;
* segurança da informação.

Para atender essas necessidades, a Synccode contratou a ConnectStar para realizar a implementação completa da infraestrutura.

---

# 4. Sobre o AutoLock

O AutoLock é um sistema voltado para localização de serviços automotivos.

A proposta da aplicação é permitir que usuários encontrem serviços automotivos próximos através de recursos de geolocalização.

A aplicação utiliza tecnologias como:

* Java;
* MySQL;
* Apache Tomcat.

Por esse motivo foi necessária a criação de um ambiente corporativo capaz de suportar a execução desses serviços.

---

# 5. Equipe do Projeto

| Nome | Cargo |
|---|---|
| Bruss Loza | LIDER INFRAESTRUTURA |
| Eduardo Mantovani | ADMINISTRADOR DE REDES |
| Enzo Becker | ANALISTA DE INFRAESTRUTURA |
| Ruan Anderson | ANALISTA DE SEGURANÇA |
| João Vitor | TÉCNICO DE REDES |
| Daniel Vieira | ANALISTA DE REDES E CONECTIVIDADE |
| Ezequiel Soares | TÉCNICO DE REDES |
| Victor Gabriel | ADMINISTRADOR DE REDES |

---

# 6. Equipamentos Utilizados

Durante o desenvolvimento do projeto foram utilizados os seguintes equipamentos:

**Servidores**

* 1 Servidor Linux Firewall
* 1 Servidor Linux Aplicação (MySQL e Tomcat)
* 1 Windows Server 2025

**Rede**

* 1 Switch
* 1 Access Point D-Link DIR-819
* Cabos de rede

**Estações**

* 2 Notebooks
* 2 Monitores

**Equipamentos auxiliares**

* 1 Smartphone utilizado para testes de conectividade wireless

---

# 7. Topologia da Infraestrutura

A infraestrutura foi desenvolvida utilizando arquitetura centralizada.

Fluxo da rede:

<img width="699" height="539" alt="topologia" src="https://github.com/user-attachments/assets/dd15dbf9-fbf0-47a8-aabf-5ab7294d7601" />

O Linux Firewall atua como gateway principal da rede.

O Switch é responsável pela distribuição da conectividade para todos os dispositivos.

O Windows Server fornece autenticação, DNS e DHCP.

O servidor Linux hospeda os serviços necessários para a aplicação.

O Access Point fornece conectividade wireless para dispositivos móveis e estações de trabalho.

---

# 8. Plano de Endereçamento IP

**Endereços Fixos**

| Equipamento        | Endereço IP   |
| ------------------ | ------------- |
| Linux Firewall     | 192.168.0.1   |
| Access Point       | 192.168.0.2   |
| Windows Server     | 192.168.0.10  |
| Linux MySQL/Tomcat | 192.168.0.110 |

---

**DHCP**

Faixa de distribuição de endereços:

```
192.168.0.100 até 192.168.0.200
```

---

**Domínio**

Domínio corporativo utilizado:

```
infra.tec
```

---

# 9. Serviços Implementados

**Linux Firewall**

O servidor Linux Firewall foi responsável pelo controle e segurança da rede.

Serviços configurados:

* NAT;
* DNSMasq;
* Firewall;
* Gateway;
* Bloqueio de sites;
* Netdata.

Funções:

* acesso à internet;
* roteamento;
* controle de tráfego;
* segurança da rede;
* monitoramento.

---

**Windows Server**

O Windows Server foi responsável pelos serviços corporativos da infraestrutura.

Serviços implementados:

* Active Directory;
* DNS;
* DHCP;
* Compartilhamento de arquivos;
* Scripts de logon;
* IIS.

Também foram criados:

* usuários;
* grupos;
* pastas compartilhadas;
* domínio corporativo.

**Websites**

Foram desenvolvidos dois websites:

**Site Institucional ConnectStar**

Site institucional da empresa.

**Portal Abrir Chamado**

Portal de suporte técnico exibindo mensagem de "Em construção".

---

**Linux Aplicação**

O servidor Linux de aplicação foi preparado para suportar o sistema AutoLock.

Serviços instalados:

* Java 25.0.1;
* MySQL 8.4.9;
* Apache Tomcat 11.0.22;
* Netdata.

Ferramentas auxiliares:

* MySQL Workbench.

---

**Monitoramento**

Foi utilizado o Netdata para monitoramento dos servidores Linux.

O monitoramento permitiu acompanhar:

* uso de CPU;
* uso de memória;
* utilização da rede;
* processos;
* desempenho dos serviços.

---

# 10. Desenvolvimento do Projeto

## Dia 1 — 15/05/2026

**Início do Projeto**

O primeiro dia foi dedicado à busca e preparação dos equipamentos que seriam utilizados durante o desenvolvimento da infraestrutura.

Inicialmente foram selecionados notebooks para utilização como estações de trabalho. Alguns equipamentos apresentaram defeitos e precisaram ser substituídos até que fossem encontrados dois notebooks funcionais com Windows 10 instalado.

Como os equipamentos foram encontrados apenas no final do período, poucas configurações puderam ser realizadas.

---

**Preparação do Windows Server**

Foi localizado o computador destinado ao Windows Server.

Como ainda não existia mídia de instalação disponível, foi criado um pendrive bootável utilizando:

* Ventoy;
* ISO do Windows Server 2025.

---

**Linux Firewall**

Também foi identificado o equipamento que seria utilizado como Linux Firewall.

Após diversos testes em máquinas disponíveis, foi encontrado um equipamento funcional.

Devido ao tempo disponível, o Debian ainda não foi instalado nesse dia.

---

**Linux Aplicação**

Foi realizada apenas a instalação inicial do Debian Linux no servidor destinado ao MySQL e Apache Tomcat.

---

**Organização Física**

Todos os equipamentos receberam identificação através de etiquetas.

Foram identificados:

* servidores;
* notebooks;
* roteador;
* cabos de rede.

Essa prática facilitou a organização da infraestrutura durante o restante do projeto.

---

## Dia 2 — 18/05/2026

**Preparação dos Notebooks**

Os notebooks receberam os softwares necessários para o projeto.

Softwares instalados:

| Software        | Versão |
| --------------- | ------ |
| Java            | 25.0.1 |
| Eclipse         | 4.37.0 |
| XAMPP           | 3.3.0  |
| MySQL Workbench | 8.0.45 |

Durante o processo, um notebook apresentou defeito e precisou ser substituído.

---

**Windows Server**

O pendrive criado anteriormente apresentou problemas.

Foi necessário criar uma nova mídia de instalação utilizando:

* Rufus;
* Windows Server 2025.

---

**Linux Firewall**

Foi identificada falha relacionada ao DNSMasq.

Como solução, foi realizada uma reinstalação completa do sistema.

Após a reinstalação foram configurados:

* NAT;
* DNSMasq;
* Firewall;
* Gateway.

Endereço configurado:

```
192.168.0.1
```

Ao final do dia o servidor já conseguia transmitir acesso à internet.

---

**Linux Aplicação**

Foi identificado que versões incorretas dos softwares haviam sido instaladas.

Por esse motivo ficou definido que o ambiente seria reinstalado posteriormente.

---

## Dia 3 — 19/05/2026

**Problemas Iniciais**

No início do dia houve dificuldade na conectividade do firewall devido a problemas no roteador.

Foi realizado um reset no equipamento para continuidade dos trabalhos.

---

**Instalação do Windows Server**

Foi concluída a instalação do Windows Server 2025.

Serviços instalados:

* Active Directory;
* DNS;
* DHCP.

---

**Configuração da Rede**

IP do servidor:

```
192.168.0.10
```

Configuração DHCP:

| Configuração | Valor         |
| ------------ | ------------- |
| Início       | 192.168.0.50  |
| Fim          | 192.168.0.200 |
| Gateway      | 192.168.0.1   |
| DNS          | 192.168.0.10  |

---

**Domínio**

Foi criado o domínio:

```
auto.tec
```

---

**Testes**

Foi realizado teste de resolução de nomes utilizando:

```
ping auto.tec
```

Resultado:

- Funcionando corretamente.

---

**Linux Aplicação**

Foram instalados:

* Java 25.0.1;
* Apache Tomcat.

O MySQL ainda permaneceu pendente.

---

## Dia 4 — 20/05/2026

**Organização da Infraestrutura**

Foi realizada a reorganização dos equipamentos e adicionado um switch para centralização da rede.

---

**Troca do Roteador**

O roteador utilizado inicialmente apresentou falhas.

Foi substituído por:

```
D-Link Wi-Fi Gigabit AC1300 MU-MIMO
```

Configurado como Access Point.

---

**Linux Firewall**

Foram configurados:

* NAT;
* DNSMasq;
* Gateway.

Entretanto a internet apresentava comportamento instável.

Sintoma:

* funcionava por alguns minutos;
* depois parava completamente.

---

**Linux Aplicação**

Instalações concluídas:

| Serviço | Versão  |
| ------- | ------- |
| Java    | 25.0.1  |
| MySQL   | 8.4.9   |
| Tomcat  | 11.0.22 |

---

**Problemas Encontrados**

* Internet instável;
* Wi-Fi não conectava corretamente;
* dificuldades de comunicação na rede.

---

## Dia 5 — 21/05/2026

**Active Directory**

Foi criada a Unidade Organizacional:

```
AutoLock
```

---

**Usuários**

Foram criados os usuários:

* Convidado1
* Convidado2

---

**Integração ao Domínio**

Os dois notebooks foram adicionados ao domínio:

```
auto.tec
```

Testes realizados:

* Notebook 1 → Convidado1
* Notebook 2 → Convidado2

Resultado:

- Login funcional.

---

**Access Point**

O endereço IP foi alterado para:

```
192.168.0.2
```

---

**Problema de DNS**

Durante os testes foi identificado que os dispositivos recebiam conectividade, porém não conseguiam navegar na internet.

Diagnóstico inicial:

* possível falha de DNS.

A correção ficou pendente para o próximo dia.

---

## Dia 6 — 22/05/2026

**Reinstalação do Firewall**

Como os problemas persistiam, foi realizada nova reinstalação do Linux Firewall.

---

**Planejamento de Monitoramento**

Foi definido o uso do Netdata para monitoramento dos servidores.

Servidores previstos:

* Linux Firewall;
* Linux MySQL/Tomcat.

---

**Desenvolvimento da Planta**

Também foi iniciada a criação da planta física da empresa Synccode para utilização na apresentação.

---

**Problema de Rede**

Mesmo após as configurações, os dispositivos não conseguiam acessar a internet.

Após diversos testes foi identificado um detalhe importante:

As interfaces de rede estavam sendo utilizadas em posições inadequadas.

---

**Correção**

Após nova configuração das placas de rede, NAT e DNSMasq:

- Internet funcionando.

---

**Situação ao Final do Dia 6**

Concluído:

* Linux Firewall funcional;
* NAT configurado;
* DNSMasq configurado;
* Gateway operacional;
* Internet funcionando.

Pendente:

* Instalação do Netdata;
* Continuação da infraestrutura corporativa.

---

## Dia 7 — 25/05/2026

**Organização da Infraestrutura**

As atividades começaram com a montagem e organização dos equipamentos da infraestrutura.

Durante os primeiros testes do dia, a internet voltou a apresentar instabilidade, funcionando em alguns momentos e deixando de funcionar em outros.

---

**Windows Server**

Foi realizada a organização administrativa do ambiente.

Atividades executadas:

* criação de usuários;
* criação de grupos;
* organização da estrutura do Active Directory.

Objetivos:

* gerenciamento centralizado;
* controle de acesso;
* preparação do ambiente corporativo.

---

**Linux Firewall**

Foram implementadas regras de bloqueio de sites.

Objetivos:

* demonstrar políticas de segurança;
* controlar acesso à internet;
* simular ambiente corporativo.

Resultado:

- bloqueio de sites funcionando.

---

**Linux Aplicação**

Foi iniciada a instalação do Netdata.

Entretanto, devido à instabilidade da rede, a instalação não pôde ser concluída.

---

**Documentação e Apresentação**

Foi iniciado o desenvolvimento do diagrama da infraestrutura utilizando Cisco Packet Tracer.

Também foram realizados ajustes nos slides da apresentação.

---

## Dia 8 — 26/05/2026

**Finalização do Diagrama**

Foi concluído o diagrama lógico da infraestrutura no Cisco Packet Tracer.

Objetivos:

* representar a arquitetura da rede;
* auxiliar na apresentação do projeto;
* documentar a infraestrutura.

---

**Websites no Windows Server**

Foi configurado o IIS e desenvolvidos dois websites.

**Site Institucional ConnectStar**

Objetivo:

* representar a empresa prestadora de serviços.

Resultado:

- publicado com sucesso.

---

**Portal Abrir Chamado**

Foi criado um portal de suporte técnico.

O portal exibia a mensagem:

```
Em construção
```

Resultado:

- publicado com sucesso.

---

**Linux Aplicação**

Foi iniciada nova tentativa de instalação do Netdata.

Entretanto, problemas de conectividade ainda impediam sua conclusão.

---

**Diagnóstico da Rede**

Após diversos testes, surgiu a suspeita de falha em uma interface de rede.

Hardware identificado:

```
Realtek RTL8169
```

A hipótese levantada era que a instabilidade poderia estar relacionada à placa de rede utilizada pelo Linux Firewall.

---

## Dia 9 — 27/05/2026

**Investigação da Instabilidade**

Após novos testes foi levantada uma segunda hipótese:

o problema poderia estar sendo causado pelo roteador.

---

**Substituição do Equipamento**

Foi utilizado um novo equipamento:

```
D-Link DIR-819 Dual Band
```

Ao remover o roteador anterior, a internet voltou a funcionar normalmente.

Conclusão:

- o problema estava relacionado ao roteador anterior.

---

**Reconfiguração do Access Point**

O novo equipamento foi configurado como Access Point.

Resultado:

- conectividade funcionando.

Observação:

Alguns aplicativos ainda apresentavam dificuldades no envio de mensagens, apesar do acesso à internet estar funcional.

---

**Windows Server**

Foi iniciada a criação das pastas dos usuários do domínio.

Objetivos:

* organização dos arquivos;
* compartilhamento de recursos;
* simulação de ambiente corporativo.

---

**Linux Aplicação**

Foi concluída a instalação do Netdata.

Resultado:

- monitoramento funcional.

---

## Dia 10 — 28/05/2026

**Linux Aplicação**

Foi realizada a configuração do MySQL Workbench.

Objetivos:

* administração do banco de dados;
* validação da conectividade.

Resultado:

- funcionando corretamente.

---

**Netdata**

O servidor Linux de aplicação passou a contar com:

* Netdata;
* MySQL;
* Tomcat;
* Java;
* Workbench.

---

**Linux Firewall**

Foi iniciada a instalação do Netdata.

Entretanto, erros impediram a conclusão da configuração.

---

**Windows Server**

Foram implementados:

* mapeamento de pastas;
* scripts de logon;
* compartilhamentos.

Objetivos:

* automatização;
* organização dos usuários;
* gerenciamento centralizado.

Resultado:

- funcionando corretamente.

---

## Dia 11 — 01/06/2026

**Organização dos Equipamentos**

Foi realizada nova organização da infraestrutura.

---

**Formatação dos Notebooks**

Os notebooks foram formatados.

Motivo:

* os softwares anteriormente instalados não seriam mais necessários.

Resultado:

- notebooks formatados.

---

**Linux Firewall**

Foi concluída a instalação do Netdata.

Resultado:

- monitoramento funcional.

---

**Windows Server**

Foi iniciada a instalação do MySQL Workbench.

Durante esse processo surgiu um problema crítico.

---

**Problema de Autenticação**

Após uma atualização do Windows Server:

* o sistema reiniciou normalmente;
* o acesso funcionou inicialmente;
* posteriormente o login deixou de funcionar.

Mensagem apresentada:

```
A senha está incorreta. Tente novamente.
```

Mesmo utilizando a senha correta, o acesso não era permitido.

Diversos testes foram realizados sem sucesso.

Conclusão preliminar:

- possível necessidade de reinstalação completa.

---

## Dia 12 — 02/06/2026

**Reinstalação do Windows Server**

Foi confirmada a impossibilidade de recuperação do acesso administrativo.

Solução adotada:

* formatação completa;
* reinstalação do Windows Server.

Resultado:

- servidor restaurado.

---

**Novo Domínio**

Durante a reinstalação foi definido um novo domínio:

```
infra.tec
```

O domínio anterior (**auto.tec**) foi descontinuado.

---

**Reconfiguração dos Serviços**

Foram reinstalados:

* Active Directory;
* DNS;
* DHCP.

Também foram recriados:

* usuários;
* grupos;
* compartilhamentos;
* scripts;
* websites.

Resultado:

- infraestrutura restaurada.

---

**Websites**

Foram recriados:

* Site ConnectStar;
* Portal Abrir Chamado.

Resultado:

- funcionando normalmente.

---

**Workbench**

Foi concluída a instalação do MySQL Workbench no Windows Server.

Resultado:

- funcionando.

---

## Dia 13 — 03/06/2026

**Integração Final**

Os notebooks foram adicionados novamente ao domínio:

```
infra.tec
```

Resultado:

- autenticação funcional.

---

**Instalação do PuTTY**

Foi realizada a instalação do PuTTY nos notebooks.

Objetivos:

* acesso remoto;
* administração dos servidores;
* testes de conectividade.

Resultado:

- instalado com sucesso.

---

**Validação Final**

Foram realizados testes completos na infraestrutura.

Serviços validados:

**Windows Server**

- Active Directory

- DNS

- DHCP

- Compartilhamentos

- IIS

- Domínio infra.tec

---

**Linux Firewall**

- NAT

- DNSMasq

- Firewall

- Netdata

- Internet

---

**Linux Aplicação**

- Java

- MySQL

- Apache Tomcat

- Netdata

- Workbench

---

**Rede**

- Switch

- Access Point

- Rede cabeada

- Rede wireless

- Comunicação entre dispositivos

---

**Encerramento**

Ao final dos testes:

```
Projeto finalizado com sucesso.
Todos os equipamentos funcionando corretamente.
```

A infraestrutura foi entregue para utilização da empresa Synccode.

A partir desse momento, a equipe da Synccode passou a ser responsável pela execução do sistema AutoLock sobre a infraestrutura desenvolvida pela ConnectStar.

---

# 11. Planta da Empresa

Para tornar o projeto mais próximo de um ambiente corporativo real, foi criada uma representação física da empresa Synccode utilizando o Cisco Packet Tracer.

A planta contém:

* recepção;
* suporte;
* documentação;
* desenvolvimento;
* monitoramento;
* servidores;
* rack de equipamentos;
* estações de trabalho.

<img width="1500" height="600" alt="synccode" src="https://github.com/user-attachments/assets/65aa236c-2482-4443-be61-128152163d71" />

---

# 12. Dificuldades Encontradas

Durante o desenvolvimento do projeto foram encontrados diversos desafios técnicos:

* notebooks defeituosos;
* erros no DNS;
* reinstalações do Debian;
* problemas de NAT;
* instabilidade da internet;
* falha do roteador original;
* problemas de conectividade wireless;
* suspeita de falha da Realtek RTL8169;
* falha de autenticação após atualização do Windows Server;
* necessidade de reinstalação completa do Windows Server.

Todos os problemas foram solucionados até a conclusão do projeto.

---

# 13. Resultados Obtidos

Ao final do projeto foram entregues:

- Linux Firewall funcional

- NAT configurado

- DNSMasq configurado

- Firewall configurado

- Bloqueio de sites

- Netdata funcional

- Windows Server funcional

- Active Directory

- DNS

- DHCP

- Compartilhamento de arquivos

- Scripts de logon

- IIS

- Site ConnectStar

- Portal Abrir Chamado

- Linux Aplicação funcional

- Java

- MySQL

- Apache Tomcat

- MySQL Workbench

- Access Point funcional

- Rede cabeada

- Rede wireless

- Comunicação entre dispositivos

- Domínio infra.tec

---

# 14. Conclusão

Este Projeto Integrador permitiu aplicar na prática conhecimentos adquiridos ao longo do curso técnico, especialmente nas áreas de:

* redes de computadores;
* administração Linux;
* administração Windows Server;
* infraestrutura corporativa;
* segurança de rede;
* monitoramento;
* documentação técnica.

Durante o desenvolvimento foram enfrentados desafios reais de infraestrutura, exigindo diagnóstico, testes, substituição de equipamentos e reconfiguração de serviços.

Ao final do projeto, a ConnectStar entregou uma infraestrutura corporativa completa e funcional para a empresa Synccode, composta por servidores Linux e Windows, serviços de autenticação, rede corporativa, monitoramento, hospedagem web e conectividade cabeada e wireless.

Todos os objetivos definidos no início do projeto foram alcançados, permitindo que a Synccode utilizasse a infraestrutura para execução e demonstração do sistema AutoLock.

---