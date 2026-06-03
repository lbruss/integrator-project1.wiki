# 10. Desenvolvimento do Projeto (Continuação)

## Dia 7 — 25/05/2026

### Organização da Infraestrutura

As atividades começaram com a montagem e organização dos equipamentos da infraestrutura.

Durante os primeiros testes do dia, a internet voltou a apresentar instabilidade, funcionando em alguns momentos e deixando de funcionar em outros.

---

### Windows Server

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

### Linux Firewall

Foram implementadas regras de bloqueio de sites.

Objetivos:

* demonstrar políticas de segurança;
* controlar acesso à internet;
* simular ambiente corporativo.

Resultado:

✅ bloqueio de sites funcionando.

---

### Linux Aplicação

Foi iniciada a instalação do Netdata.

Entretanto, devido à instabilidade da rede, a instalação não pôde ser concluída.

---

### Documentação e Apresentação

Foi iniciado o desenvolvimento do diagrama da infraestrutura utilizando Cisco Packet Tracer.

Também foram realizados ajustes nos slides da apresentação.

---

## Dia 8 — 26/05/2026

### Finalização do Diagrama

Foi concluído o diagrama lógico da infraestrutura no Cisco Packet Tracer.

Objetivos:

* representar a arquitetura da rede;
* auxiliar na apresentação do projeto;
* documentar a infraestrutura.

---

### Websites no Windows Server

Foi configurado o IIS e desenvolvidos dois websites.

#### Site Institucional ConnectStar

Objetivo:

* representar a empresa prestadora de serviços.

Resultado:

✅ publicado com sucesso.

---

#### Portal Abrir Chamado

Foi criado um portal de suporte técnico.

O portal exibia a mensagem:

```text
Em construção
```

Resultado:

✅ publicado com sucesso.

---

### Linux Aplicação

Foi iniciada nova tentativa de instalação do Netdata.

Entretanto, problemas de conectividade ainda impediam sua conclusão.

---

### Diagnóstico da Rede

Após diversos testes, surgiu a suspeita de falha em uma interface de rede.

Hardware identificado:

```text
Realtek RTL8169
```

A hipótese levantada era que a instabilidade poderia estar relacionada à placa de rede utilizada pelo Linux Firewall.

---

## Dia 9 — 27/05/2026

### Investigação da Instabilidade

Após novos testes foi levantada uma segunda hipótese:

o problema poderia estar sendo causado pelo roteador.

---

### Substituição do Equipamento

Foi utilizado um novo equipamento:

```text
D-Link DIR-819 Dual Band
```

Ao remover o roteador anterior, a internet voltou a funcionar normalmente.

Conclusão:

✅ o problema estava relacionado ao roteador anterior.

---

### Reconfiguração do Access Point

O novo equipamento foi configurado como Access Point.

Resultado:

✅ conectividade funcionando.

Observação:

Alguns aplicativos ainda apresentavam dificuldades no envio de mensagens, apesar do acesso à internet estar funcional.

---

### Windows Server

Foi iniciada a criação das pastas dos usuários do domínio.

Objetivos:

* organização dos arquivos;
* compartilhamento de recursos;
* simulação de ambiente corporativo.

---

### Linux Aplicação

Foi concluída a instalação do Netdata.

Resultado:

✅ monitoramento funcional.

---

## Dia 10 — 28/05/2026

### Linux Aplicação

Foi realizada a configuração do MySQL Workbench.

Objetivos:

* administração do banco de dados;
* validação da conectividade.

Resultado:

✅ funcionando corretamente.

---

### Netdata

O servidor Linux de aplicação passou a contar com:

* Netdata;
* MySQL;
* Tomcat;
* Java;
* Workbench.

---

### Linux Firewall

Foi iniciada a instalação do Netdata.

Entretanto, erros impediram a conclusão da configuração.

---

### Windows Server

Foram implementados:

* mapeamento de pastas;
* scripts de logon;
* compartilhamentos.

Objetivos:

* automatização;
* organização dos usuários;
* gerenciamento centralizado.

Resultado:

✅ funcionando corretamente.

---

## Dia 11 — 01/06/2026

### Organização dos Equipamentos

Foi realizada nova organização da infraestrutura.

---

### Formatação dos Notebooks

Os notebooks foram formatados.

Motivo:

* os softwares anteriormente instalados não seriam mais necessários.

Resultado:

✅ notebooks formatados.

---

### Linux Firewall

Foi concluída a instalação do Netdata.

Resultado:

✅ monitoramento funcional.

---

### Windows Server

Foi iniciada a instalação do MySQL Workbench.

Durante esse processo surgiu um problema crítico.

---

### Problema de Autenticação

Após uma atualização do Windows Server:

* o sistema reiniciou normalmente;
* o acesso funcionou inicialmente;
* posteriormente o login deixou de funcionar.

Mensagem apresentada:

```text
A senha está incorreta. Tente novamente.
```

Mesmo utilizando a senha correta, o acesso não era permitido.

Diversos testes foram realizados sem sucesso.

Conclusão preliminar:

⚠️ possível necessidade de reinstalação completa.

---

## Dia 12 — 02/06/2026

### Reinstalação do Windows Server

Foi confirmada a impossibilidade de recuperação do acesso administrativo.

Solução adotada:

* formatação completa;
* reinstalação do Windows Server.

Resultado:

✅ servidor restaurado.

---

### Novo Domínio

Durante a reinstalação foi definido um novo domínio:

```text
infra.tec
```

O domínio anterior (**auto.tec**) foi descontinuado.

---

### Reconfiguração dos Serviços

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

✅ infraestrutura restaurada.

---

### Websites

Foram recriados:

* Site ConnectStar;
* Portal Abrir Chamado.

Resultado:

✅ funcionando normalmente.

---

### Workbench

Foi concluída a instalação do MySQL Workbench no Windows Server.

Resultado:

✅ funcionando.

---

## Dia 13 — 03/06/2026

### Integração Final

Os notebooks foram adicionados novamente ao domínio:

```text
infra.tec
```

Resultado:

✅ autenticação funcional.

---

### Instalação do PuTTY

Foi realizada a instalação do PuTTY nos notebooks.

Objetivos:

* acesso remoto;
* administração dos servidores;
* testes de conectividade.

Resultado:

✅ instalado com sucesso.

---

### Validação Final

Foram realizados testes completos na infraestrutura.

Serviços validados:

#### Windows Server

✅ Active Directory

✅ DNS

✅ DHCP

✅ Compartilhamentos

✅ IIS

✅ Domínio infra.tec

---

#### Linux Firewall

✅ NAT

✅ DNSMasq

✅ Firewall

✅ Netdata

✅ Internet

---

#### Linux Aplicação

✅ Java

✅ MySQL

✅ Apache Tomcat

✅ Netdata

✅ Workbench

---

#### Rede

✅ Switch

✅ Access Point

✅ Rede cabeada

✅ Rede wireless

✅ Comunicação entre dispositivos

---

### Encerramento

Ao final dos testes:

```text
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

**Inserir imagem da planta da empresa Synccode.**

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

✅ Linux Firewall funcional

✅ NAT configurado

✅ DNSMasq configurado

✅ Firewall configurado

✅ Bloqueio de sites

✅ Netdata funcional

✅ Windows Server funcional

✅ Active Directory

✅ DNS

✅ DHCP

✅ Compartilhamento de arquivos

✅ Scripts de logon

✅ IIS

✅ Site ConnectStar

✅ Portal Abrir Chamado

✅ Linux Aplicação funcional

✅ Java

✅ MySQL

✅ Apache Tomcat

✅ MySQL Workbench

✅ Access Point funcional

✅ Rede cabeada

✅ Rede wireless

✅ Comunicação entre dispositivos

✅ Domínio infra.tec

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

# Anexos

## Anexo A — Diagrama da Infraestrutura

**Inserir imagem do diagrama lógico da rede.**

---

## Anexo B — Planta da Empresa Synccode

**Inserir imagem da planta física da empresa.**

---

## Anexo C — Infraestrutura Física

**Inserir fotos da infraestrutura montada.**

---

## Anexo D — Websites Desenvolvidos

**Inserir capturas do Site ConnectStar e do Portal Abrir Chamado.**

---

## Anexo E — Simulação Cisco Packet Tracer

**Inserir imagens da topologia lógica e da demonstração de comunicação entre os notebooks.**

---