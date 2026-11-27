# Prompt de Investigação: Achado do Amazon GuardDuty

Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

**O achado:**
- **Tipo:** UnauthorizedAccess:EC2/SSHBruteForce
- **Recurso afetado:** Instância EC2 em sub-rede pública, que hospeda a API de homologação de um e-commerce.
- **Severidade:** 8.0, alta
- **Quando:** Entre 02h10 e 03h40 de uma terça-feira, horário de Brasília.
- **O que o GuardDuty descreve:** Tentativas repetidas de login por SSH na porta 22, partindo de um único endereço IP externo, durante cerca de noventa minutos.

**Quem vai ler sua resposta:** A pessoa de plantão da equipe de infraestrutura, que conhece bem Linux e está começando agora em segurança na AWS.

**O que eu preciso ao final:** Decidir se derrubo o acesso à instância agora ou se continuo investigando antes de agir.

**Contexto do ambiente, até onde eu consigo confirmar hoje:**
- A instância hospeda a API de homologação. Se ela sair do ar, o time de QA para, mas nenhum cliente é afetado.
- Quem acessa é só o time de desenvolvimento, por SSH, a partir do escritório e da VPN da empresa.
- O security group libera a porta 22 para qualquer origem, herdado de quando o ambiente foi criado. CloudTrail está habilitado na região e os VPC Flow Logs estão ativos nessa VPC. A instância usa par de chaves, sem autenticação por senha.
- Ainda não verifiquei se alguma tentativa de login teve sucesso, nem se o endereço de origem aparece em outros achados.

**Responda sempre nesta ordem:**
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

**Regras que você sempre segue:**
- Use apenas os dados que eu forneci. Nunca invente ID de instância, endereço IP de origem, número de conta, horário ou regra de security group.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.