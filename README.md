# Acervo do O Caminho

Arquivos baixados sob demanda pelo app [O Caminho](https://github.com/samuelgnascimento-cmyk/o-caminho).
O catálogo de cada pasta fica dentro do app (`public/data/acervo.json` e `public/data/acervo-biblias.json`).

- `livros/<n>.json.gz`: livros cristãos do [Projeto Gutenberg](https://www.gutenberg.org), de autores falecidos até 1955
  (domínio público no Brasil, Lei 9.610/98, art. 41). O número é o do livro no Gutenberg. Capítulos e parágrafos;
  as referências bíblicas estão marcadas como `⟦JHN.3.16|John 3:16⟧`. Gerado por `scripts/build_acervo.py`.
- `biblias/<id>.json.gz`: Bíblias e Novos Testamentos do [eBible.org](https://ebible.org), somente os marcados como
  de distribuição livre (domínio público ou licenças Creative Commons). A licença de cada uma vai no campo `license`.
  Convertidos do USFM sem alterar o texto. Gerado por `scripts/build_biblias.ts`.

Os textos pertencem ao domínio público ou aos seus detentores, conforme indicado em cada arquivo.

## `audiovisual/`: Laboratório Audiovisual de Línguas

Mídia pesada do laboratório, baixada só quando o aluno abre a sala (e guardada offline se ele fixar).
Os dados de cada item (tempos, perguntas, créditos) ficam no app, em `src/lib/audiovisual/`.

- `cenas/<id>.mp4` (H.264 480p, AAC mono 64k, 7–9 s): Dublagem no Congelamento.
  Todos de *His Girl Friday* (Howard Hawks, Columbia, 1940), registro não renovado, domínio público nos EUA;
  cópia de <https://archive.org/details/his_girl_friday>. `discurso` (0.9.18): a nota do governador ditada na sala de imprensa (51:53–52:04).
- `mudos/<id>.mp4` (sem som, ~15 s): narração ao vivo. Prelinger Archives / Internet Archive:
  `moinho` e `forno` = *Bread: The Staff of Life* (mudo, c. 1920); `ferreiros` = *Blacksmith Scene* (Edison, 1893);
  `rua` = *A Trip Down Market Street* (Miles Brothers, 1906); `oficina` = *Automotive Service* (1940);
  `tempestade` = *Rain for the Earth* (WPA, 1937, governo federal dos EUA);
  `ovelhas` = *Sheep* (The Texas Company, 1954; aviso de copyright de 1954, renovação não localizada).
  Trilha de inglês (0.9.18), todos Prelinger Archives marcados como domínio público (CC Public Domain Mark) no Internet Archive:
  `despertar`, `ida-trabalho`, `cozinha`, `cafe-familia`, `telefone` = *Have I Told You Lately That I Love You?* (USC, 1958, `HaveITol1958`);
  `jantar-familia`, `cumprimento` = *A Date with Your Family* (1950, `DateWith1950`); `pedestre` = *When You Are a Pedestrian* (1948, `WhenYouA1948`);
  `trem`, `metro` = *Arteries of New York City* (1941, `Arteries1941`); `grafica`, `tipografo` = *Printing* (1947, `Printing1947`);
  `despedida` = *How to Go Places* (1954, `HowtoGoP1954`); `manha`, `fabrica` = *From Dawn to Sunset* (Chevrolet, 1937, `FromDawn1937`);
  `refeicao` = *Good Eating Habits* (1951, `GoodEati1951`). Recortes de 10–24 s, 320×240, sem som.
  A1 da Trilha (#19-A), 20–28 s, sem som: `a1-mesa`, `a1-louca`, `a1-carro`, `a1-telefone` = *Have I Told You Lately…* (1958);
  `a1-visitas`, `a1-jantar` = *A Date with Your Family* (1950); `a1-almoco` = *Good Eating Habits* (1951);
  `a1-rua` = *When You Are a Pedestrian* (1948); `a1-malas` = *How to Go Places* (1954).
  A2 da Trilha (#19-B), 75–100 s, sem som: `a2-cozinha`, `a2-chegada` = *A Date with Your Family* (1950);
  `a2-viagem`, `a2-mapa` = *How to Go Places* (1954); `a2-pontes` = *Arteries of New York City* (1941);
  `a2-manha`, `a2-ligacoes` = *Have I Told You Lately…* (1958); `a2-domingo` = *A Day of Thanksgiving* (Centron, 1951, `DayofTha1951`).
- `filmes/<id>.mp4` (320×240, H.264 CRF 30, AAC mono 48k, com som): filmes narrados longos das aulas-mosaico da Trilha
  (B2 4–7 min, C1 5–10, C2 8–15), com checkpoints e transcrição no app (`src/lib/escolinguas/trilha/filmes.ts`).
  Prelinger Archives, domínio público (CC Public Domain Mark) no Internet Archive:
  `tipografia` = *Printing* (Burton Holmes / Vocational Guidance Films, 1947, `Printing1947`), 5:30 a partir de 0:20;
  `arterias` = *Arteries of New York City* (Encyclopaedia Britannica Films, 1941, `Arteries1941`), inteiro, 9:28;
  `atomo` = *A Is for Atom* (John Sutherland Productions para a General Electric, 1953, `isforAto1953`), inteiro, 14:43.
  B1 da Trilha (#19-C), trechos com som de 2–4 min, legenda e paradas no app (`trilha/filmesB1.ts`):
  `b1-jantar` (0:15, 3:05), `b1-surpresas` (3:35, 2:45) e `b1-boasmaneiras` (6:40, 3:20) = *A Date With Your Family* (Simmel-Meservey, 1950, `DateWith1950`);
  `b1-barriga` (1:45, 3:15) e `b1-cafe` (5:45, 3:40) = *Good Eating Habits* (Coronet, 1951, `GoodEati1951`);
  `b1-sem-peru` (0:30, 3:50), `b1-gratidao` (6:15, 3:55) e `b1-pai` (10:00, 2:10) = *A Day of Thanksgiving* (Centron, 1951, `DayofTha1951`);
  `b1-chaves` (2:25, 3:50) = *How to Go Places* (Jam Handy para a Chevrolet, 1954, `HowtoGoP1954`).
- `filmes/b2-*.mp4` (Trilha #19-D, B2): trechos com som de 4–5,5 min (início, duração) do Prelinger Archives:
  `b2-sala-azul` (0:04, 4:18), `b2-carro` (3:20, 5:00) e `b2-conferencia` (8:25, 4:47) = *Getting Along With Parents* (Encyclopaedia Britannica Films, 1954, `0018_Getting_Along_With_Parents_18_43_08_07`; domínio público, obra de 1954);
  `b2-quem-manda` (3:48, 4:30) e `b2-orcamento` (8:16, 4:10) = *Who's Boss?* (Affiliated Film Producers, 1950, `WhosBoss1950`);
  `b2-kennedy` (1:37, 5:23) e `b2-nixon` (7:26, 5:14) = *1960 Kennedy-Nixon Debate (Part I)* (`1960_kennedy-nixon_1`);
  `b2-temper` (2:48, 5:02) e `b2-controle` (9:13, 4:04) = *Control Your Emotions* (Coronet, 1950, `ControlY1950`);
  `b2-convite` (0:25, 4:35) e `b2-encontro` (4:56, 4:54) = *Are You Popular?* (Coronet, 1947, `0248_Are_You_Popular_E00020_19_00_34_00`; domínio público nos EUA).
- `filmes/c1-*.mp4` (Trilha #19-E, C1): trechos com som de 5–7 min (início, duração), velocidade nativa, do Internet Archive:
  `c1-walter` (3:28, 7:04) e `c1-bruce` (10:28, 7:14) = *His Girl Friday* (Howard Hawks, Columbia, 1940, `his_girl_friday_ipod`; domínio público, direitos não renovados);
  `c1-lixao` (1:44, 5:56) e `c1-gala` (9:04, 5:58) = *My Man Godfrey* (Gregory La Cava, Universal, 1936, `MyManGodfrey1936`; domínio público, direitos não renovados);
  `c1-invencao` (9:05, 5:26) e `c1-heloch` (20:28, 5:12) = *Meet John Doe* (Frank Capra, 1941, `meet_john_doe_ipod`; domínio público, direitos não renovados);
  `c1-esqui` (3:39, 5:04) e `c1-cia` (18:58, 5:24) = *Charade* (Stanley Donen, Universal, 1963, `charade-1963-cary-grant-audrey-hepburn-comedy-mystery-romance-thriller-full-movie`; domínio público, lançado sem aviso de copyright);
  `c1-semana` (7:20, 6:05) = *1960 Kennedy-Nixon Debate (Part II)* (NBC, 07/10/1960, `1960_kennedy-nixon_2`; Prelinger, Public Domain Mark).
- `filmes/c2-*.mp4` (Trilha #19-F, C2): cenas longas com som de 8–9,5 min (início, duração), velocidade nativa, sem adaptação, do Internet Archive:
  `c2-apolice` (17:50, 9:00) e `c2-mollie` (33:00, 9:30) = *His Girl Friday* (1940, `his_girl_friday_ipod`; domínio público, direitos não renovados);
  `c2-mordomo` (14:30, 9:00) e `c2-tommy` (42:19, 8:41) = *My Man Godfrey* (1936, `MyManGodfrey1936`; domínio público, direitos não renovados);
  `c2-discurso` (44:30, 9:00) e `c2-clube` (58:10, 8:20) = *Meet John Doe* (1941, `meet_john_doe_ipod`; domínio público, direitos não renovados);
  `c2-dyle` (44:00, 9:00) e `c2-canfield` (71:30, 9:00) = *Charade* (1963, `charade-1963-cary-grant-audrey-hepburn-comedy-mystery-romance-thriller-full-movie`; domínio público, lançado sem aviso de copyright).
  O mosaico da unidade C2-4 usa o `atomo.mp4` inteiro (14:43).
- `fotos/<id>.jpg` (Olhar de Detetive): Farm Security Administration / Office of War Information, Library of Congress
  (obras do governo federal dos EUA, domínio público). Russell Lee (Pilottown 1938, Funkley 1937, Tombstone 1940,
  Winton 1937), Arthur Rothstein (Newport 1937), Ben Shahn (Plain City 1938). O número do item da LoC está no app.
