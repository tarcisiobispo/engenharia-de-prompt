# Engenharia de Prompt: Do Controle de Tokens aos Sistemas Agênticos

Trilha educacional gratuita e aberta em 10 partes (da Parte 0 à Parte IX), com 39 módulos, vídeos curtos, quizzes práticos por cenário, glossário técnico, bibliografia científica e Projeto Integrador.

## Como publicar no GitHub Pages

1. Faça upload do arquivo `index.html` na raiz deste repositório.
2. Em **Settings > Pages**, selecione **Deploy from a branch**, branch `main` e pasta `/ (root)`.
3. Salve e aguarde cerca de 1 minuto para a URL ficar disponível.

## Como ativar o recebimento real de feedbacks (Formspree)

Por padrão, o botão **EDITAR** de cada módulo e o painel de feedback do rodapé salvam os comentários localmente no navegador (`localStorage`), com opções de **Exportar JSON** e **Copiar resumo**.

Para receber os comentários diretamente por e-mail ou painel:

1. Crie uma conta gratuita em https://formspree.io e crie um novo formulário.
2. Copie a URL do endpoint (no formato `https://formspree.io/f/SEU_ID`).
3. No arquivo `index.html`, localize a constante:
   ```js
   const FEEDBACK_ENDPOINT = '';
   ```
4. Cole a URL entre as aspas e faça o commit/upload novamente.
