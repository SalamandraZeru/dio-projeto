# dio-projeto
dio-projeto

# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 19 de Janeiro de 2026
**Empresa:** Abstergo Industries (Divisão Farmacêutica)
**Responsável:** Rafael Augusto

## Introdução

Este relatório apresenta o processo de implementação de ferramentas de nuvem na empresa Abstergo Industries, realizado por Rafael Augusto. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar a diminuição de custos imediatos, automatizar processos operacionais e garantir a proteção de dados sensíveis de saúde em conformidade com a LGPD.

## Descrição do Projeto

O projeto foi estruturado em 3 etapas fundamentais para a modernização da infraestrutura da rede de farmácias:

### Etapa 1: Otimização de Armazenamento de Documentos

* **Nome da ferramenta:** Amazon S3 (com Intelligent-Tiering)
* **Foco da ferramenta:** Redução automática de custos de armazenamento
* **Descrição de caso de uso:** Armazenamento de longo prazo de receitas digitais e registros de venda. O **S3 Intelligent-Tiering** move automaticamente arquivos pouco acessados para classes de armazenamento mais baratas, reduzindo o custo sem impactar a disponibilidade caso um fiscal precise consultar um documento antigo.

### Etapa 2: Disponibilidade e Eficiência Computacional

* **Nome da ferramenta:** Amazon EC2 Auto Scaling
* **Foco da ferramenta:** Ajuste de capacidade sob demanda
* **Descrição de caso de uso:** Gestão do tráfego do e-commerce e sistema de estoque. O serviço garante que, durante picos de acesso (como em períodos de Black Friday ou crises sanitárias), o sistema permaneça estável, desligando os recursos excedentes em horários de baixo movimento para evitar gastos desnecessários.

### Etapa 3: Segurança de Dados e Conformidade (LGPD)

* **Nome da ferramenta:** Amazon RDS
* **Foco da ferramenta:** Banco de dados gerenciado com alta disponibilidade e segurança
* **Descrição de caso de uso:** Centralização dos dados dos pacientes e histórico de medicamentos. O RDS facilita o cumprimento da LGPD através de criptografia em repouso e em trânsito, além de realizar backups automatizados e oferecer o recurso Multi-AZ para garantir que o sistema de vendas nunca fique offline por falhas no banco de dados.

---

## Conclusão

A implementação conduzida por Rafael Augusto na Abstergo Industries projeta uma operação mais enxuta e segura. Além da economia financeira direta, a empresa passa a contar com uma infraestrutura resiliente e preparada para auditorias de dados. Como próximo passo, recomenda-se a análise do **AWS IAM** para um controle ainda mais rigoroso de quem pode acessar as informações dos pacientes.

