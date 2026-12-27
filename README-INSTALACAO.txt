PULSEFIT PWA v86 — AJUSTES DE USABILIDADE

1) Envie TODO o conteúdo desta pasta para a raiz do repositório GitHub Pages, substituindo os arquivos existentes.
2) Confirme que index.html está na raiz, ao lado de manifest.webmanifest e service-worker.js.
3) Faça Commit changes e aguarde o GitHub Pages concluir a publicação.
4) No celular, feche o PulseFit e abra novamente pelo endereço HTTPS. O Service Worker v86 atualizará o cache.

Alterações v86:
- Navegação inferior ajustada para cinco colunas (Ficha, Treinos, Calendário, Dieta e Timer).
- Mapa GPS compacto dentro da ficha de corrida.
- Removidos do painel inline os controles GPS duplicados, cronômetro/tempo duplicado, histórico e cartões redundantes.
- Mantidos o cronômetro original da corrida e seus controles; eles comandam o GPS.
- Reset do cronômetro finaliza o segmento GPS atual para não deixar rastreamento ativo em segundo plano.

Faça backup dos dados no próprio PulseFit antes de atualizar. Não limpe o armazenamento do navegador.


V86: mapa em tela cheia na corrida com painel inferior deslizante, expansível e recolhível.
