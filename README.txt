Sistema de Triagem e Organização de Extratos Bancários em PDF

Descrição
Sistema desenvolvido em Python para execução no Google Colab com o objetivo de automatizar a leitura, identificação e organização de extratos bancários em PDF. A solução identifica automaticamente o tipo de extrato (Conta Corrente ou Aplicação), analisa transações relevantes, destaca eventos encontrados e salva os arquivos processados em pastas estruturadas por dia e categoria.

Problema
A conferência manual de extratos para separação de receitas, despesas, tarifas, aplicações e resgates é demorada, suscetível a erros e dificulta a padronização do controle financeiro e da auditoria.

Solução
Desenvolvimento de um sistema automatizado que realiza leitura do conteúdo textual do PDF, identifica palavras-chave específicas, detecta eventos financeiros por data, faz o pareamento entre extrato de aplicação e conta corrente quando aplicável e gera novos PDFs organizados por categoria.

Funcionalidades
Permite upload de múltiplos PDFs, identifica automaticamente o tipo de extrato pela primeira página, extrai o dia pelo nome do arquivo, cria pastas automáticas (DESPESA, RECEITA e TARIFA), destaca transações como aplicação, resgate e rendimento, processa lançamentos padrão da conta corrente e salva arquivos com nomenclatura padronizada.

Estrutura Esperada
Os arquivos devem conter no nome o padrão _DD_MM_AAAA para identificação do dia. Para pareamento, aplicação e conta corrente devem compartilhar trecho comum no nome.

Fluxo de Execução
Realizar upload dos extratos no Colab, o sistema identifica, processa, organiza em pastas por dia e categoria e gera os PDFs destacados automaticamente.

Tecnologias
Python 3, PyMuPDF (fitz) e Google Colab.

Objetivo
Automatizar a organização de extratos bancários, reduzir trabalho manual e aumentar a eficiência no controle financeiro.