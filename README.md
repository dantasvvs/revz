# Rivau

**Seus amigos agora são seus rivais.** Plataforma competitiva para jogar com a turma: comunidades,
desafios x1, ranking por jogo com temporadas mensais, missões com fichas gratuitas e uma loja de cosméticos.

**[Abrir o Rivau →](https://rivau.vercel.app)** · **[Baixar para Windows](https://rivau.vercel.app/baixar)** · em acesso antecipado

![Página inicial do Rivau: duas esferas 3D ligadas por um raio de energia, acima do título “Seus amigos agora são seus rivais.”](img/rivau-home.webp)

## O que tem

| | |
|---|---|
| **Desafios x1** | O placar só vale quando os dois confirmam; sem resposta em 72 horas, vale o enviado. O campo do adversário sugere quem você já enfrentou, quem é das suas comunidades e perfis públicos. |
| **Convite por link** | Chame alguém para um x1 pelo WhatsApp ou Discord. Vale 7 dias, para a primeira pessoa que aceitar; quem não tem conta cria uma e volta para o convite. |
| **Ranking por jogo** | Rating no estilo Elo, sete faixas (Ferro a Lendário) e temporadas mensais com recompensas. |
| **Comunidades** | Grupos públicos ou com convite, com competições internas. |
| **Rivau IA** | Organizador próprio que escolhe o formato, monta as chaves e explica cada decisão. |
| **Lobby 3D** | Núcleo do jogador em Three.js que muda de cor com a próxima jogada e com a faixa de rating. |
| **Jogos com um toque** | O jogador escolhe os jogos pelas capas e tudo salva sozinho, sem formulário. |
| **Missões e loja** | Fichas ganhas jogando, trocadas por emblemas, molduras e banners. Nada é pago. |
| **Notificações** | Em tempo real para desafios, partidas e temporadas, no site e como aviso do Windows no app. |
| **App para Windows** | Tauri 2 e Rust: avisos no canto da tela mesmo com o app minimizado, atualização automática assinada, abre com o Windows e atalhos na bandeja. [Baixar](https://rivau.vercel.app/baixar) · [versões](https://github.com/dantasvvs/rivau/releases). |

## Como é feito

- **Web:** Next.js 16 (App Router, Server Actions), React 19, TypeScript e Tailwind CSS v4.
- **Dados:** Supabase com Postgres e RLS em todas as tabelas, funções `SECURITY DEFINER`, Realtime e rotinas com `pg_cron`.
- **Movimento:** Three.js com shaders próprios, GSAP e Lenis, com versão estática para quem prefere menos movimento.
- **Desktop:** Tauri 2 e Rust. O site só pode pedir uma coisa ao app, mostrar uma notificação, e só a partir do endereço do Rivau; título, texto e link são validados no Rust. Qualquer outro endereço abre no navegador.
- **Qualidade:** regras de rating, organizador e validações cobertas por testes com Vitest; deploy contínuo na Vercel.

![Tela de cadastro do Rivau](img/rivau-cadastro.webp)

## Sobre este repositório

Aqui ficam a apresentação do Rivau e os [instaladores do app para Windows](https://github.com/dantasvvs/rivau/releases).
O código-fonte é privado. Achou um problema ou tem uma ideia? [Abra uma issue](https://github.com/dantasvvs/rivau/issues).

O nome, a marca, as imagens e os instaladores do Rivau são protegidos. Todos os direitos reservados.

Feito por [Gustavo Gomes Dantas](https://dantasvvs.github.io).
