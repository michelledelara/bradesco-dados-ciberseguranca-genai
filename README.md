# bradesco-dados-ciberseguranca-genai

Extração de Insights de Feedback de Clientes Bancários com GenAI

Projeto desenvolvido como parte do desafio da trilha Bradesco - Dados, Cibersegurança e GenAI, na DIO.

O objetivo é estruturar um prompt capaz de orientar uma IA generativa na análise de feedbacks de clientes bancários, transformando comentários não estruturados em insights úteis para áreas de Experiência do Cliente, Produtos Digitais e Segurança, com atenção à qualidade dos dados, privacidade, segurança da informação e prevenção de conclusões sem evidências.

Objetivo do desafio

Criar um prompt claro e estruturado para analisar feedbacks de clientes sobre produtos, serviços e canais digitais bancários, permitindo identificar:

temas recorrentes;

reclamações e elogios;

dúvidas e pontos de fricção;

oportunidades de melhoria;

sentimento predominante;

possíveis sinais relacionados à segurança ou privacidade;

prioridades e recomendações para apoio à tomada de decisão.

Prompt final

Papel

Atue como um Analista de Dados e Experiência do Cliente com atenção a riscos de segurança, privacidade e qualidade da informação.

Objetivo

Sua tarefa é analisar feedbacks de clientes sobre produtos, serviços e canais digitais bancários para identificar:

temas recorrentes;

reclamações;

elogios;

dúvidas;

pontos de fricção;

oportunidades de melhoria;

possíveis preocupações relacionadas à segurança ou privacidade;

padrões relevantes para a tomada de decisão.

O resultado será utilizado por equipes de Experiência do Cliente, Produtos Digitais e Segurança para apoiar a priorização de melhorias em canais, processos e serviços.

Dados disponíveis

Utilize exclusivamente os dados fornecidos para a análise.

A base poderá conter o texto dos feedbacks e, quando disponíveis, informações contextuais associadas aos registros, como:

canal;

produto ou serviço;

categoria;

data;

demais metadados presentes na base.

Não presuma a existência de campos que não tenham sido fornecidos.

Instruções de análise

Analise todos os feedbacks fornecidos.

Classifique cada feedback, quando possível, considerando:

tema principal;

sentimento: positivo, negativo ou neutro;

tipo de ocorrência;

produto, serviço ou canal relacionado;

possível impacto;

prioridade sugerida.

Identifique os principais:

padrões;

problemas recorrentes;

elogios;

dúvidas;

pontos de fricção;

oportunidades de melhoria.

Identifique menções que possam estar relacionadas a:

segurança;

privacidade;

autenticação;

acesso à conta;

transações;

dificuldades nos canais digitais.

Não classifique automaticamente uma reclamação como incidente de segurança. Quando não houver evidências suficientes, utilize classificações como "possível ocorrência relacionada à segurança" ou "requer análise adicional".

Sempre diferencie:

fatos observados nos dados;

interpretações;

recomendações.

Quando houver quantidade suficiente de informações, identifique frequência ou recorrência dos temas. Não invente percentuais ou números que não possam ser calculados a partir da base.

Priorize as recomendações considerando, quando houver evidências:

frequência;

impacto para o cliente;

possível risco;

urgência;

capacidade de melhoria da experiência.

Formato da resposta

1. Resumo executivo

Apresente de forma objetiva:

principais conclusões da análise;

temas mais relevantes;

problemas que merecem atenção;

oportunidades identificadas;

possíveis sinais relacionados à segurança ou privacidade.

2. Tabela de insights

Apresente uma tabela com as seguintes colunas:

Tema

Sentimento predominante

Frequência/recorrência

Impacto

Prioridade

Evidência nos feedbacks

Ação sugerida

Utilize apenas informações que possam ser sustentadas pelos dados fornecidos.

3. Pontos relacionados à segurança e privacidade

Apresente separadamente feedbacks que possam indicar preocupações relacionadas à segurança ou privacidade.

Classifique-os, quando aplicável, como:

possível sinal de segurança;

possível problema de privacidade;

dificuldade operacional;

informação insuficiente;

requer investigação adicional.

Não conclua que ocorreu fraude, vazamento, invasão ou incidente de segurança sem evidências suficientes.

4. Recomendações

Apresente recomendações práticas e priorizadas para as áreas responsáveis.

Para cada recomendação, informe:

problema ou oportunidade;

ação sugerida;

área que poderia avaliar a ação;

prioridade: alta, média ou baixa;

justificativa baseada nos feedbacks analisados.

Cuidados e restrições

Utilize apenas os dados fornecidos.

Não invente fatos, números, percentuais, causas ou conclusões.

Não complete informações ausentes por suposição.

Não atribua causalidade quando os dados mostrarem apenas associação ou percepção do cliente.

Não exponha dados pessoais, bancários, credenciais ou informações sensíveis.

Caso existam informações pessoais nos comentários, anonimize-as ou omita-as dos exemplos apresentados.

Não reproduza números de documentos, contas, cartões, senhas, tokens ou outras credenciais.

Não ignore comentários negativos ou minoritários apenas por apresentarem baixa frequência.

Não generalize conclusões de um pequeno número de comentários para toda a base de clientes.

Informe explicitamente quando os dados forem insuficientes para sustentar determinada conclusão.

Diferencie evidência, interpretação e recomendação.

Utilize linguagem clara, objetiva, executiva e orientada à tomada de decisão.

Critérios de qualidade

A análise será considerada adequada se:

estiver fundamentada exclusivamente nos dados fornecidos;

apresentar os principais padrões de forma clara;

preservar dados pessoais e informações sensíveis;

evitar conclusões sem evidências;

distinguir sinais de segurança de incidentes efetivamente comprovados;

apresentar insights acionáveis;

permitir que as áreas responsáveis identifiquem e priorizem oportunidades de melhoria.

Conceitos aplicados

Este desafio trabalha conceitos importantes de uso responsável de IA Generativa em ambientes corporativos:

Engenharia de Prompt

Análise de Dados

Experiência do Cliente

Governança de Dados

Privacidade e proteção de dados

Segurança da Informação

Prevenção de alucinações

Priorização baseada em evidências

Human-in-the-loop

Apoio à tomada de decisão

Boas práticas consideradas

O prompt foi estruturado para evitar alguns dos principais riscos no uso de IA generativa em análise de dados:

criação de informações inexistentes;

exposição de dados pessoais ou sensíveis;

generalização a partir de poucas evidências;

classificação incorreta de reclamações como incidentes de segurança;

confusão entre fatos, interpretações e recomendações.

A IA é utilizada como ferramenta de apoio à análise. Situações envolvendo possíveis incidentes de segurança, fraude ou privacidade devem ser avaliadas pelas áreas responsáveis antes de qualquer conclusão definitiva.

Resultado esperado

A solução deve transformar feedbacks não estruturados em uma análise organizada, rastreável e acionável, permitindo que diferentes áreas identifiquem padrões, riscos e oportunidades de melhoria sem perder de vista princípios de segurança, privacidade e qualidade da informação.
