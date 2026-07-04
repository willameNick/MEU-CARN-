# Meu Carnê — Controle de Despesas

Aplicativo web (PWA) para controle de despesas pessoais, com simulação de abatimento do salário e avisos de vencimento.

**Desenvolvido por [Nick5188](https://github.com/Nick5188)**

## Funcionalidades

- Cadastro de despesas com nome, valor e data de vencimento
- Cálculo automático do total em reais (R$)
- Gráfico de pizza com a porcentagem de cada conta sobre o total
- Cadastro de salário (valor e data) com simulação de abatimento das despesas
- Status automático de cada conta: em dia, vence hoje, atrasada ou paga
- Notificações no navegador às 7:00 no dia do vencimento (enquanto o app estiver aberto)
- Exportar/importar backup dos dados em JSON
- Funciona offline como PWA instalável (ícone próprio, tela cheia)
- Dados salvos localmente no navegador (`localStorage`), sem depender de servidor

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (ex: `meu-carne`).
2. Envie todos os arquivos desta pasta para a raiz do repositório:
   ```bash
   git remote add origin https://github.com/Nick5188/meu-carne.git
   git branch -M main
   git push -u origin main
   ```
3. No repositório, vá em **Settings → Pages**.
4. Em **Source**, selecione a branch `main` e a pasta `/ (root)`.
5. Salve e aguarde alguns minutos. O app ficará disponível em:
   `https://Nick5188.github.io/meu-carne/`

## Como instalar como app no celular

1. Acesse a URL do GitHub Pages pelo Chrome (Android) ou Safari (iOS).
2. Toque no menu do navegador e escolha **"Adicionar à tela inicial"**.
3. O app abre em tela cheia, com ícone próprio, e funciona offline.

> Importante: o service worker (funcionamento offline) só funciona quando o site é servido via `https://` — não funciona abrindo o `index.html` direto do computador com duplo clique.

## Estrutura dos arquivos

```
index.html      → aplicativo completo (HTML, CSS e JS)
manifest.json   → configuração do PWA (nome, ícone, cores)
sw.js           → service worker (cache offline)
icon-192.png    → ícone do app (192x192)
icon-512.png    → ícone do app (512x512)
```

## Tecnologias

- HTML, CSS e JavaScript puro (sem frameworks)
- [Chart.js](https://www.chartjs.org/) para o gráfico de pizza
- Web Notifications API para os avisos de vencimento
- Service Worker + Web App Manifest para o PWA

## Licença

MIT © Nick5188
