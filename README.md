# Felipe Vidal

Trabalho na TI de uma empresa que presta serviço para a distribuição de energia no interior do Rio de Janeiro. O dia a dia é computador, celular corporativo, rede e chamado. Quando uma tarefa começa a se repetir, eu costumo transformar em ferramenta, e foi daí que saiu quase tudo o que está aqui.

## O que roda no trabalho

O código destes três é da empresa e não está público. Em [projetos-internos](https://github.com/fvidal7/projetos-internos) tem um resumo de cada um: o problema, o que eu construí e as decisões técnicas.

**GestTI**, sistema de gestão da TI  
Os equipamentos (computadores, celulares, chips e impressoras, com o histórico de cada um e um agente que faz check-in das máquinas), as missões da equipe num kanban, as notas e as solicitações dos gestores, aprovadas pelo gestor do contrato. React, Node/Express e MongoDB, numa VPS.

**Agente MDM**, app Android para a frota de celulares  
Faz no aparelho o que o IBM MaaS360 não faz sozinho: limpeza de arquivos com várias travas de segurança e relatórios de armazenamento, bateria, chip e consumo de dados. Os relatórios alimentam um painel web da frota, com alertas por contrato e localidade. Kotlin, sem bibliotecas externas, e Google Apps Script.

**UpFlow**, envio das filmagens das câmeras de campo  
São de 250 a 300 câmeras, espalhadas pelas bases, cujas filmagens saem dos HDs externos direto para o Google Drive. Só a base piloto envia uns 700 GB por semana. O envio tenta de novo sozinho, confere tudo por checksum, passa para outra conta quando a cota diária acaba e mostra o andamento num painel para o setor de apoio. Python, rclone e MongoDB Atlas.

## Projetos pessoais

- **[League of 2D](https://github.com/fvidal7/league-of-2d)**: MOBA 2D em pixel art para jogar com os amigos no navegador, no computador ou no celular. Servidor autoritativo em Colyseus, cliente em Phaser.
- **[Gatos Táticos](https://github.com/fvidal7/gatos-taticos)**: autobattler de gatos para celular, contra bots ou online por código de sala. [Jogar](https://gatos-taticos.vercel.app)
- **[Edito Drone](https://github.com/fvidal7/edito-drone)**: edita os vídeos do meu drone para Reels e YouTube. Faz a triagem dos takes, o recorte 9:16, a cor e a montagem na música.
- **[BateraRush](https://github.com/fvidal7/batera-rush)**: Guitar Hero para bateria eletrônica, lendo os pads por USB MIDI.
- **[Motion Engine](https://github.com/fvidal7/motion-engine)**: motion graphics escrito em código e renderizado quadro a quadro para vídeo curto.
- **[Notícias Diárias](https://github.com/fvidal7/noticias-diarias)**: reel diário de notícias feito com a Motion Engine e narração sintética.
- **[Calc3D](https://github.com/fvidal7/calc3d)**: quanto custa de verdade cada impressão 3D, contando filamento, energia, desgaste da impressora e as que deram errado.
- **[VisitRote](https://github.com/fvidal7/VisitRote)**: mapa para marcar os pontos turísticos da região que a gente já visitou. [Abrir](https://visit-rote.vercel.app)

Uso mais JavaScript e TypeScript, React, Node, Python e MongoDB. Kotlin quando o problema está no celular. Hospedo na Vercel ou em VPS.

[LinkedIn](https://www.linkedin.com/in/felipevidal-ti/) · felipevidalmo@gmail.com
