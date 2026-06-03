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

Dentro deste Projeto Integrador, a ConnectStar foi responsável por projetar, implementar e documentar toda a infraestrutura necessária para suportar o ambiente corporativo da empresa cliente.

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

| Integrante        | Cargo                                     |
| ----------------- | ----------------------------------------- |
| Bruss Loza        | Gerente de Infraestrutura / Líder Técnico |
| Eduardo Mantovani | Administrador Windows Server              |
| Enzo Becker       | Analista de Infraestrutura Windows        |
| Ruan Anderson     | Analista de Segurança e Firewall          |
| João Vitor        | Técnico de Redes e Firewall               |
| Daniel Vieira     | Analista de Redes e Conectividade         |
| Ezequiel Soares   | Técnico de Redes e Apresentador           |
| Victor Gabriel    | Administrador Linux e Banco de Dados      |

---

# 6. Equipamentos Utilizados

Durante o desenvolvimento do projeto foram utilizados os seguintes equipamentos:

## Servidores

* 1 Servidor Linux Firewall
* 1 Servidor Linux Aplicação (MySQL e Tomcat)
* 1 Windows Server 2025

## Rede

* 1 Switch
* 1 Access Point D-Link DIR-819
* Cabos de rede

## Estações

* 2 Notebooks
* 2 Monitores

## Equipamentos auxiliares

* 1 Smartphone utilizado para testes de conectividade wireless

---

# 7. Topologia da Infraestrutura

A infraestrutura foi desenvolvida utilizando arquitetura centralizada.

Fluxo da rede:

```text
Internet
   │
Linux Firewall
   │
 Switch
 ├── Windows Server
 ├── Linux MySQL/Tomcat
 ├── Access Point
 └── Notebooks
```

O Linux Firewall atua como gateway principal da rede.

O Switch é responsável pela distribuição da conectividade para todos os dispositivos.

O Windows Server fornece autenticação, DNS e DHCP.

O servidor Linux hospeda os serviços necessários para a aplicação.

O Access Point fornece conectividade wireless para dispositivos móveis e estações de trabalho.

---

### Imagem da Topologia

**Inserir aqui a imagem do diagrama da infraestrutura.**

---

# 8. Plano de Endereçamento IP

## Endereços Fixos

| Equipamento        | Endereço IP   |
| ------------------ | ------------- |
| Linux Firewall     | 192.168.0.1   |
| Access Point       | 192.168.0.2   |
| Windows Server     | 192.168.0.10  |
| Linux MySQL/Tomcat | 192.168.0.102 |

---

## DHCP

Faixa de distribuição de endereços:

```text
192.168.0.50 até 192.168.0.200
```

---

## Domínio

Domínio corporativo utilizado:

```text
infra.tec
```

---

# 9. Serviços Implementados

## Linux Firewall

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

## Windows Server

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

### Websites

Foram desenvolvidos dois websites:

#### Site Institucional ConnectStar

Site institucional da empresa.

#### Portal Abrir Chamado

Portal de suporte técnico exibindo mensagem de "Em construção".

---

## Linux Aplicação

O servidor Linux de aplicação foi preparado para suportar o sistema AutoLock.

Serviços instalados:

* Java 25.0.1;
* MySQL 8.4.9;
* Apache Tomcat 11.0.22;
* Netdata.

Ferramentas auxiliares:

* MySQL Workbench.

---

## Monitoramento

Foi utilizado o Netdata para monitoramento dos servidores Linux.

O monitoramento permitiu acompanhar:

* uso de CPU;
* uso de memória;
* utilização da rede;
* processos;
* desempenho dos serviços.

---