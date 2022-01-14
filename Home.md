
# AH - AgileHealth

# Documento de Visão 


## Histórico de Revisões


| Data | Versão | Descrição | Autor |
| ----- | ----- | ----- | ----- |
| 04/01/2022 | 1.0 | Versão inicial | Jéssica Martins; Kevin Vilar; Thiago Machado |
| 05/01/2022 | 1.1 | Processos de negócio, descrição das características do produto e requisitos não funcionais | Jéssica Martins; Kevin Vilar; Thiago Machado |

# INTRODUÇÃO
Tendo em vista a crescente busca por uma vida mais saudável e a dificuldade dos profissionais de saúde de compartilhar diferentes dados de anamnese sobre um mesmo paciente. O AgileHealth surge como solução para permitir aos pacientes agendamento para diversos serviços de saúde disponibilizando para os profissionais todas as informações adquiridas em consultas anteriores do paciente.

## Objetivo
Criar um sistema que possibilite uma pessoa marcar uma consulta médica para uma determinada especialidade ou emergência e que permita ao profissional de saúde acessar os laudos de consultas anteriores do paciente. 

## Escopo
No escopo do projeto está incluso o gerenciamento de agendamentos, descrição com laudo da consulta, acesso posterior pelo profissional de saúde e avaliação da consulta pelo paciente. As funcionalidades estão descritas a seguir: <br/>
Marcar consulta; <br/>
Cancelar consulta; <br/>
Confirmação da consulta pelo médico; <br/>
Escrever laudo da consulta; <br/>
Avaliação do paciente. <br/>

## Fora do Escopo
O projeto não inclui: <br/>
Consulta on-line; <br/>
Consulta da rede credenciada do plano; <br/>
Pagamento online da consulta; <br/>
Execução de exames; <br/>
Diagnóstico sem a consulta de um médico. <br/>

# CONTEXTO DO NEGÓCIO

## Relato do Problema
O sistema pretende facilitar o contato do médico com o paciente, através da automatização do processo de marcar consultas. Ao utilizar o telefone, podem acontecer inúmeros imprevistos que impossibilita o paciente entrar em contato com o médico, como problemas de instabilidade na rede de telefonia ou rede ocupada, que muitas vezes acontece devido a alta procura de pacientes. Com o auxílio da tecnologia, podemos tornar este processo mais prático, além de não precisar que um profissional esteja disponível para tal função. <br/>
	Também é possível ter acesso à agenda do médico, o que facilita encontrar um horário disponível que se encaixe nas agendas dos pacientes. Com acesso direto a todos os horários disponíveis em um período de tempo, o processo de marcar a consulta se torna mais rápido. <br/>
	Outro problema que visamos resolver é a descentralização dos médicos em diferentes plataformas. Buscamos organizar consultas, laudos, avaliações em um só lugar, permitindo o acompanhamento de um paciente por diferentes médicos de forma mais precisa. <br/>
	A plataforma integrará médicos e pacientes de forma organizada e otimizada, com marcação de consultas, acompanhamento das consultas realizadas e avaliação posterior. Assim os pacientes também poderão basear suas escolhas em feedbacks de outros usuários. <br/>


## Processo de Negócio 

![](https://github.com/jessoliveiram/AgileHealth/blob/main/bpmn_image.png)

### Riscos Identificados

A tabela a seguir apresenta os riscos identificados nessa etapa. Vale ressaltar que a relação de riscos do projeto deve ser revisitada durante todas as etapas do mesmo.

| Descrição do Risco | Possível Solução | Probabilidade | Impacto |
| ----- | ----- | ----- | ----- |
| Paciente não saber usar a interface | Fazer testes A/B com usuário | média | grave |
| Software ficar fora do ar | Monitoração | alta | grave |
| Falha na comunicação com banco de dados | Usar banco com replicação (alta disponibilidade) | alta | grave |
| Perder a base de dados | Manter backup | baixa | grave |
| Vazamento de informações | Criptografar dados sensíveis | baixa | grave | 

# STAKEHOLDERS DO PROJETO

## Papéis e Responsabilidades

Cliente:

- Patrocinar o projeto; 
- Levantar necessidades;
- Avaliar a solução 

Product Owner:

- Definir o escopo do sistema;
- Representar o cliente no desenvolvimento do projeto.

Scrum Master: 

- Planejar as etapas de desenvolvimento;
- Representar a equipe no desenvolvimento do projeto.

Desenvolvedor: 

- Trabalhar na construção dos artefatos de software 

## Relação dos Stakeholders 

| Nome do Profissional | Papel | 
| ----- | ----- |
| Jéssica Martins de Oliveira | Desenvolvedora |
| Kevin Vilar de Faria | Desenvolvedor, Product Owner |
| Thiago Machado | Desenvolvedor, Scrum Master |
| Toacy C. Oliveira | Gerente de Projeto |
| Letícia Liberatori | Cliente |

# CARACTERÍSTICAS DO PRODUTO

## Paciente:

**Marcar consulta:** Consiste na escolha da especialidade de atendimento (consulta ou emergência), criando uma consulta com status pendente. 
Em caso de consulta: escolha da especialidade do médico, local e médicos disponíveis; acesso à agenda e escolha de um horário disponível para atendimento. Após a solicitação de consulta, deve-se esperar a confirmação do médico. <br/> <br/>
Em caso de emergência, é escolhido o local de atendimento e o médico com disponibilidade mais próxima será direcionado para o atendimento. 
**Exibir consultas:** Essa opção estará disponível tanto para os pacientes quanto para os médicos. Uma página mostrará todas as consultas associadas ao usuário. <br/> <br/>
**Cancelar consulta:** Depois que uma consulta é marcada, ela fica disponível para ser consultada pelo paciente e então, há a possibilidade de cancelamento. <br/> <br/>
**Avaliar consulta:** Após uma consulta, o paciente poderá avaliar o médico, com nota de 1 a 5, com objetivo de ajudar outros pacientes na escolha. <br/> 

## Profissional de saúde:

**Confirmar consulta:** Quando uma solicitação de consulta é enviada pelo paciente, o profissional de saúde deverá confirmar em sua agenda a consulta e esta ficará com status confirmada. <br/> <br/>
**Exibir consultas:** Essa opção estará disponível tanto para os pacientes quanto para os médicos. Uma página mostrará todas as consultas associadas ao usuário. <br/> <br/>
**Descrição da consulta:** Após a realização da consulta, o médico poderá descrever o atendimento, com características importantes do paciente, notas do atendimento, exames pedidos e laudos. Este relatório estará disponível a qualquer médico que confirmar a consulta daquele paciente, como forma de ter acesso às consultas anteriores, mesmo que esta tenha sido realizada por um médico diferente. <br/>

**Futuras features:**

* Médico poderá marcar em sua agenda espaços de horário em que está disponível;
* Quando houver uma solicitação de consulta pelo paciente, o médico será notificado;
* Quando houver um cancelamento de consulta pelo paciente, o médico será notificado;
* Quando houver uma confirmação de consulta pelo médico, o paciente será notificado;
* Consulta por convênio;
* Otimização do filtro de busca.

# RESTRIÇÕES 

## Linguagens de Programação

A linguagem de programação utilizada será o JAVA e o sistema deverá rodar nos principais navegadores do mercado.

## Padrões de Desenvolvimento

A aplicação será desenvolvida de acordo com a arquitetura da plataforma AgileKIP.

## Requisitos Não Funcionais

* Testes automatizados para as principais funcionalidades.
* Garantir que as informações de um usuário não fiquem expostas.
* Tolerância a falhas na comunicação com dependências como por exemplo com o banco de dados.
* Monitoramento dos principais serviços com base em métricas de uso e logs.
* A aplicação deve ser executada utilizando o mínimo de recurso computacional para diminuir custos. 









