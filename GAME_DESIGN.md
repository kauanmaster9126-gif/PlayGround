# Entre Ruas — Game Design Document e plano técnico

**Versão:** protótipo web jogável 0.1 · **Idioma:** pt-BR · **Gênero:** sandbox de convivência/exploração em mundo aberto compacto.

## 1. Visão do jogo

Um passeio livre por uma pequena cidade goiana inspirada em Orizona. A fantasia principal é viver um dia cotidiano: caminhar pela praça, cumprimentar moradores, conhecer padarias e restaurantes, pegar uma bicicleta ou skate, registrar descobertas no celular e encontrar histórias leves da vizinhança. O tom é acolhedor e observacional, não uma simulação de violência.

**Pilares**
1. Lugar reconhecível: ruas, praça central, comércio de bairro, residências e vegetação do Cerrado.
2. Liberdade com consequência social: as ações geram conversas, publicações e reputação.
3. Rotina viva: moradores cruzam caminhos, passeiam, conversam e frequentam os comércios.
4. Acesso imediato: controles simples, HUD legível e nenhum objetivo obrigatório.

### Premissa geográfica e de produção
O protótipo contém uma malha urbana artesanal com praça, quadras, calçadas e estabelecimentos fictícios; é uma interpretação visual de cidade interiorana de Goiás, **não um levantamento fiel do mapa real de Orizona**. Para uma produção que exija fidelidade cartográfica, a equipe deve importar dados OSM/levantamento autorizado, conferir licenças e atribuição, validar nomes/ruas e revisar a escala com residentes. Não usar dados pessoais ou interiores privados. Os nomes de NPCs e lojas desta demo são inventados.

## 2. Loop principal

1. Explorar uma quadra e localizar pontos de interesse no minimapa.
2. Conversar (Q/E), visitar um comércio ou pegar um veículo.
3. Receber comida, reputação e publicações no feed da vizinhança.
4. Marcar um novo destino ou alternar a câmera; continuar no próprio ritmo.

Não há condição de derrota no protótipo. A barra de vida e atenção policial são indicadores reservados para extensões; a demo atual não oferece combate, armas ou perseguições.

## 3. Mapa, cenografia e arte

**Escala da demo:** mundo de 2400 × 1900 unidades, cinco eixos viários principais por direção, quadras residenciais, Centro, Praça da Matriz, pista de skate, 14 comércios, vegetação e props posicionados proceduralmente. A organização sugere uma cidade compacta; não coincide com coordenadas de uma cidade real.

**Direção de arte atual:** ilustração top-down com paleta de terra, telhados quentes, verdes apagados e sinalização clara. Sombras planas e formas leves mantêm boa leitura em Canvas 2D. O minimapa apresenta ruas, comércio, moradores próximos e waypoint.

**Alvos para produção 3D:**
- Captura/validação cartográfica: delimitar área de jogo, projetar coordenadas, corrigir altimetria e simplificar geometria para jogabilidade. Gerar blocos próprios a partir de dados permitidos e manter procedência/licenças num `ASSET_REGISTER.md`.
- Biblioteca modular: fachadas residenciais, muros, postes, calçadas, pontos de ônibus, mobiliário e vegetação do Cerrado. Criar variações de material/decoração sem copiar interiores de propriedades reais.
- PBR: base color, normal, roughness e ambient occlusion; texel density e UV consistentes. Texturas em 1K/2K para assets de jogo, mipmaps, compressão apropriada e LODs. Não é necessário tornar todos os pisos brilhantes: roughness deve refletir o material.
- Definir orçamento de cena por plataforma, LODs, occlusion/visibility culling, instancing para árvores e mobiliário repetido e streaming de células fora da área visível.

## 4. Sistemas de jogo

### Controles previstos
| Ação | Controle |
|---|---|
| Movimento / corrida | WASD ou setas / Shift |
| Interagir | E |
| Smartphone | F |
| Câmera | C |
| Cumprimentar | Q |
| GPS | Clique no minimapa |

A câmera da demo alterna três níveis de zoom. O rótulo “imersiva” é uma aproximação de enquadramento, **não** uma câmera 3D de primeira pessoa com corpo e mãos. Um build de produção deverá usar câmera FPS com braços e pernas visíveis (animação de locomotion), além de terceira pessoa próxima/distante.

### Comércios e consumo
Mercados, padarias, lanchonetes e restaurantes possuem interação por proximidade. Comprar/provar comida aumenta o contador de refeições e reputação e publica um item social. Na demo, consumo é instantâneo e sem economia ou inventário persistente. Próxima etapa: cardápio, preços fictícios, moedas de teste, fila, assentos e estados de pedido.

### Veículos
Carro, moto, patinete, bicicleta e skate estão distribuídos pelo cenário. E monta/desmonta; aceleração simples e direção baseada na orientação do movimento. Próxima etapa: modelo de handling por categoria, curvas, frenagem, suspensão, câmera e regras de trânsito acessíveis. Apenas categorias listadas; sem helicópteros ou barcos.

### Smartphone e redes sociais
Feed local com posts predefinidos e eventos produzidos pela partida, abas Feed/Serviços/Perfil, pedidos de comida, chamada de carro e atalhos de saúde/guarda. A demo não comunica com serviços externos nem publica dados reais. Para produção, tudo deve permanecer em backend isolado de teste, com dados fictícios, consentimento e moderação. NPC que vê o jogador correr pode registrar um post narrativo genérico — sem foto real ou gravação exportada.

### NPCs
A demo usa agentes com alvo de passeio, velocidade, estado e chance de postagem quando o jogador passa correndo. A arquitetura alvo separa decisão, navegação e apresentação. Rotinas sugeridas: casa → comércio → praça → casa; conversar em pares; comer; olhar o celular; atravessar apenas em pontos seguros. Reatividade deve priorizar curiosidade, cumprimento, afastamento e pedido de ajuda. Não incentivar agressão real.

**Modelo de dados sugerido:**
```text
NPCIdentity { id, displayName, palette, personaTags, homePOI, routineId }
NPCState { position, velocity, currentGoal, activity, mood, needs, socialCooldown }
NPCMemory { witnessedEvents[], knownNPCs[], lastPlayerInteraction }
SocialPost { authorId, eventType, safeSummary, createdAt, visibility }
```
Cada NPC tem ID estável e identidade ficcional. Separar perfil, simulação e feed; não guardar dados pessoais do jogador.

## 5. Arquitetura técnica da demo

Sem framework ou dependências obrigatórias. `index.html` contém HUD/celular, `styles.css` apresentação responsiva e `game.js` mundo, simulação, renderização e entrada. A demo roda com `file://` ou servidor estático.

**Estruturas em `game.js`:** `player`, arrays `shops`, `props`, `trees`, `vehicles`, `npcs`, `particles` e `posts`; laço fixo visual por `requestAnimationFrame`, `update(dt)` e `render()`. HUD DOM é atualizado por funções de interface. O minimapa é outro Canvas com escala do mundo. Instâncias são dados JS e não objetos físicos 3D.

**Separação recomendada quando crescer:**
```text
src/
  core/GameLoop, InputMap, EventBus, SaveService
  world/WorldStreaming, POIRegistry, RoadGraph, SpawnDirector
  actors/PlayerController, VehicleController, NPCController
  ai/UtilityBrain, RoutineScheduler, Perception, Navigation
  interaction/Interactable, FoodShop, SocialActions
  simulation/DestructionManager, WeatherClock, WantedDirector
  ui/HUD, Minimap, PhoneApp, Accessibility
  presentation/AnimationGraph, Audio, VFX
```
O protótipo atual permanece num único arquivo para ser fácil de abrir e remixar; essa árvore é orientação de refatoração, não diretórios que já existam.

## 6. Plano passo a passo para produção 3D

### Engine recomendada
**Unreal Engine 5** para a meta de apresentação 3D fotorrealista: World Partition/Data Layers, Chaos Physics/Destruction, Niagara, Animation Blueprints, Lumen e ferramentas de paisagem. Avaliar desempenho em hardware-alvo antes de habilitar Lumen/Virtual Shadow Maps em toda a cidade. Unity HDRP é alternativa se a equipe já domina C#; não misturar pipeline de renderização entre engines.

### Marcos
1. **Vertical slice:** uma quadra, uma loja, praça, um NPC, bicicleta, primeira/terceira pessoa, interação, save local; medir FPS/CPU/GPU/memória.
2. **Mapa:** validar fonte/licença de mapa, GIS → coordenadas de jogo, road graph e zonas; prototipar World Partition, streaming e navmesh por célula.
3. **Personagem:** Enhanced Input; Character Movement; câmera FPS/TPS; IK de pés/mãos, locomotion blend spaces, montaria e animações de interação.
4. **Rotinas e comércio:** POIs com horários, scheduler, navegação e filas; serviços do celular simulados localmente.
5. **Arte:** kits modulares, materiais PBR, vegetação, iluminação, céu, áudio ambiente e LOD.
6. **Interação física:** canais de colisão e orçamento de destrutibilidade; replicação/salvamento só se multiplayer for aprovado (fora do escopo atual).
7. **Polimento:** acessibilidade, telemetria local opt-in, testes de performance, revisão de segurança/conteúdo e validação com jogadores.

## 7. Implementação dos sistemas avançados (alvos de produção, não presentes na demo)

### IA de NPCs
- Percepção por distância/visibilidade e eventos sem varrer todo o mapa a cada frame; atualizar agentes distantes em frequências menores.
- Utility AI escolhe atividade entre rotina, loja, conversa, descanso, curiosidade e afastamento. Scheduler entrega metas; navegação calcula caminho no road/nav graph; Animator apresenta o estado.
- Contexto social com cooldowns, limites de repetição e eventos narrativos. Chamadas de serviço são UI simulada; não chamar autoridades reais.
- Depuração: desenhar goal/path/state sobre NPC selecionado, seed reproduzível e logs por evento.

### Destruição
- Manter a maioria dos objetos estáticos e baratos. Somente props selecionados recebem estado intacto/quebrado; vidro e pequenos objetos usam VFX + troca por fragmentos pré-fraturados, não simulação ilimitada de cada caco.
- Chaos Geometry Collections em itens grandes escolhidos; fragmentos com limite, sleep/cull, vida curta, pooling e replicação de evento. Desativar colisões detalhadas fora da área próxima.
- Classificar material (madeira, vidro, metal, concreto), evento de impacto, força/limiar, som e partículas; impedir destruição de elementos de navegação/segurança e controlar consequências. Persistir apenas mudanças importantes e versionadas.
- Testar pico de centenas de fragmentos; fallback para decal/partícula em hardware modesto. “Quase tudo destrutível” é custo incompatível com objetos únicos simulados sempre: usar níveis de fidelidade.

### Céu, iluminação e reflexos
- SunSky/SkyAtmosphere, Volumetric Clouds com preset de qualidade, fog e curva de iluminação ao longo do horário. Lua/estrelas aparecem em noite e gradiente de dawn/dusk; nuvens animadas com limite de custo.
- Lumen reflections/indirect lighting conforme plataforma e perfil de qualidade; SSR pode complementar, não cobre o que está fora da tela. Materiais PBR com roughness correto. Poças/ruas molhadas ativam camada de chuva e parâmetros de material; evitar espelho uniforme no asfalto.
- Reflexos em tempo real em todas as superfícies não são garantíveis/performance-friendly. Definir hierarquia: veículo e vitrines hero, Lumen/SSR em áreas visíveis, probes/captures para superfícies secundárias. Medir GPU e oferecer preset reduzido.

### Ragdoll e impactos
- Skeletal Physics Asset com massas/limites estáveis, blend de animação para física, impulses limitados e recuperação assistida após queda. Desligar simulação quando distante/oculto. Nunca aplicar forças que arremessem o ator para fora da área segura. Testar clipping, escadas, impactos repetidos e retorno a locomotion.
- Referência é uma sensação de peso e reatividade, não copiar ativos/comportamentos de terceiros. O protótipo Canvas usa sprites/posições; não tem ragdoll.

### Câmeras e animação
- FPS: câmera no head socket com corpo sombreado sem cabeça visível, mãos em camada first-person e braços animados por locomotion/itens; evitar clipping em parede. TPS próxima e afastada usam spring arm e colisão.
- Animações em Animation Blueprint com locomotion por velocidade/direção, turn-in-place, start/stop, comer, celular, assento, mounts e reações leves. Motion matching opcional apenas com orçamento validado.

## 8. Interface, acessibilidade e qualidade

HUD atual: minimapa com waypoint e NPCs próximos, reputação, barra de vida placeholder, atenção placeholder, clima, relógio, POI e controles. Próximas opções: tamanho de fonte, remapeamento, reduzir movimento, alto contraste, desligar flashes, legendas e suporte a controle.

**Critérios de aceite para a demo:** abre sem build; movimento responsivo; câmera alternável; pelo menos 10 POIs; comércio interativo; cinco categorias de veículos; smartphone funcional; NPCs visíveis; clique de GPS; HUD responsivo. Não prometer fotorrealismo, cidade geograficamente fiel, simulação física, multiplayer ou conteúdo persistente nesta versão.

## 9. Riscos e limites

Escopo de cidade aberta + NPCs + destruição + reflexos é produção de equipe e requer orçamento por plataforma. Evitar scraping/uso de imagens ou assets sem direitos, exposição de residências específicas, nomes/rostos reais e qualquer rede social conectada. Nesta build os moradores, postagens e lojas são ficcionais; não existe backend, monetização, coleta de dados, sistema de armas nem violência simulada.
