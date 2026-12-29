# Prospecta — sistema de prospecção de clientes

Arquivo único (`index.html`), sem build, sem servidor e sem custo: funciona abrindo o arquivo no celular/PC e também hospedado. Feito para vender sites, sistemas e automações com IA (VSS Cap / Jonathan Ventura).

## O que faz

- **Início**: KPIs, meta diária com progresso, funil, gráfico de 7 dias, follow-ups do dia e alerta de proposta vencendo.
- **Buscar leads reais**: por nicho + cidade via OpenStreetMap (Nominatim + Overpass), por CNPJ via BrasilAPI, cadastro manual e importação CSV — com dedupe.
- **Score de oportunidade 0–100** com breakdown explicado (sem site, telefone, nicho, empresa ativa, auditoria etc.).
- **Leads**: busca, filtros (etapa, nicho, score, site, telefone, campanha, tag), ordenação, ações em lote e exportação CSV.
- **Pipeline Kanban** (arrastar no PC, setas no celular) com timeline automática.
- **Abordagens**: gerador por canal (WhatsApp, e-mail, Instagram, LinkedIn) × objetivo × oferta, com dor específica do nicho/auditoria, copiar, abrir `wa.me`/`mailto`, registrar envio e cadência automática D+2/D+5/D+10. Histórico com marcar resposta.
- **Tarefas**: atrasadas, hoje e próximas; concluir e reagendar.
- **Mais**: relatórios (conversão por nicho/canal/oferta, previsão ponderada, motivos de perda, melhor dia/horário), campanhas/segmentos, biblioteca de respostas e objeções, rota do dia para visitas e ajuda com atalhos (Ctrl+K busca global; teclas 1–7 trocam de aba).
- **Extras por lead**: auditoria de presença digital que gera os argumentos da mensagem, links de pesquisa (Google/Maps/rota/Instagram), roteiro de qualificação, reunião no Google Agenda ou `.ics`, proposta rápida imprimível, calculadora de ROI e marcação "não contatar" (opt-out).
- **Config**: seus dados, catálogo de ofertas editável (preço/prazo), meta diária, backup JSON (exportar/importar) e apagar tudo.

## Como usar

1. Abra `index.html` no navegador (ou a cópia `prospecta.html`). Comece vazio ou clique em "Carregar 6 exemplos" para conhecer — dá para remover em 1 clique.
2. Rotina: **Buscar → qualificar (auditoria) → abordar → follow-up nas Tarefas → proposta**.
3. Faça **backup JSON toda semana** em Config: os dados vivem no navegador do aparelho (localStorage). O JSON é como você migra de celular/PC.

## Publicar grátis no GitHub Pages

1. Crie um repositório (ex.: `prospecta`) e suba o `index.html` na raiz.
2. No repositório: **Settings → Pages → Branch: main / (root) → Save**.
3. Em ~1 minuto o app fica em `https://SEU-USUARIO.github.io/prospecta/` — abra no celular e adicione à tela inicial. (Vercel/Netlify: arrastar a pasta também funciona.)

> Atenção: cada navegador/aparelho tem seus próprios dados. Publicar o app não sincroniza os leads entre aparelhos — para isso, exporte/importe o backup JSON.

## Limites honestos das APIs públicas

- **OpenStreetMap (Overpass/Nominatim)**: gratuito e sem chave, mas nem toda empresa está cadastrada lá e muitas não têm telefone/site. Em cidade grande, prefira raio menor (2–5 km) para responder rápido; se o servidor estiver lento, o app tenta um segundo servidor e avisa com botão de tentar de novo.
- **BrasilAPI (CNPJ)**: dados públicos da Receita; telefone/e-mail podem estar desatualizados e nem toda empresa tem e-mail cadastrado.
- **Sem scraping**: o app não coleta Instagram/Google — ele só monta links de pesquisa para você abrir e conferir manualmente.
- **Mensagens**: o app gera e abre o WhatsApp/e-mail com o texto pronto; quem envia é você. Respeite quem pedir para não ser contatado (marque opt-out no lead).
