# Doce Gastronomia — Encomendas & ERP (PWA Completo com Identidade Visual)

Sistema web e PWA instalável da **Doce Gastronomia**, já configurado com os ícones oficiais, vitrine da marca, recibo digital ilustrado, imagem de compartilhamento (WhatsApp/Instagram) e atualização automática no GitHub Pages.

## Arquivos incluídos na raiz do repositório
- `index.html` — Aplicação principal (vitrine/encomendas do cliente + painel ERP da confeiteira).
- `manifest.json` — Configuração do aplicativo instalável (PWA) com ícones adaptáveis (`any` e `maskable`).
- `sw.js` — Service Worker (`v3`) com cache offline de todos os ícones e atualização automática.
- `logo-doce-gastronomia.png` — Ícone principal (`512x512`) com letra `D` circular no fundo menta e margem de segurança.
- `icon-512x512.png` — Ícone de alta resolução (`512x512`) para instalação e splash screen.
- `icon-192x192.png` — Ícone para tela inicial do celular (`192x192`).
- `favicon.png` — Ícone para aba do navegador (`64x64`).
- `wordmark-doce-gastronomia.png` — Assinatura *Doce GASTRONOMIA* usada no topo da página e no recibo digital.
- `og-doce-gastronomia.png` — Cartão de pré-visualização (`1200x630`) para links enviados no WhatsApp e redes sociais.
- `modelo-produtos-doce-gastronomia.csv` — Planilha modelo para importar/exportar produtos.

## Como atualizar no GitHub Pages
1. Envie **todos os arquivos acima** para a raiz do seu repositório no GitHub (substituindo os antigos `index.html`, `manifest.json` e `sw.js`).
2. Aguarde cerca de 1 minuto para o GitHub Pages publicar a nova versão.
3. Ao abrir o aplicativo no celular, o `sw.js` detectará a versão `v3` automaticamente e aplicará os novos ícones e visual.
