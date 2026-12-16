# Formulário de feedback (Google Forms)

O site, o botão **Send feedback** do menu do jogo e o link no fim de cada partida abrem todos o
mesmo formulário. É grátis, não precisa de servidor e as respostas caem numa planilha.

## Criar (uns 10 minutos)

1. Entre em forms.google.com com a sua conta Google e clique em **Em branco**.
2. Título: **Layout: Ultimate Disc · Feedback**. Descrição:
   > Thanks for playing! This is a beta made by one person, and every answer gets read.
   > Pode responder em português. 🇧🇷
3. Crie as perguntas abaixo (em inglês, que é o idioma padrão; a descrição já avisa que pode
   responder em português).
4. **Configurações › Respostas:** deixe *Coletar e-mails* **desligado** (assim ninguém precisa
   fazer login e responde mais gente). Em **Configurações › Apresentação**, a mensagem de
   confirmação: *Thanks! Obrigado! See you on the field.*
5. **Respostas › Vincular ao Planilhas** para ver tudo numa planilha.
6. Clique em **Enviar › 🔗 (link) › Encurtar URL** e copie o link `https://forms.gle/...`.
7. Me mande o link: eu troco nos dois lugares (abaixo) e gero a próxima versão do jogo.

## Perguntas

| # | Pergunta | Tipo | Obrigatória |
|---|---|---|---|
| 1 | **How much did you enjoy it?** | Escala linear 1 a 5 (1 = *Not for me*, 5 = *Loved it*) | sim |
| 2 | **Do you play ultimate?** | Múltipla escolha: *Yes, I play on a team* · *I've played a few times* · *No, never* | sim |
| 3 | **What felt right?** | Parágrafo | não |
| 4 | **What felt off or confusing?** (rules, AI, controls, camera…) | Parágrafo | não |
| 5 | **Did you find a bug?** Tell what happened and when. | Parágrafo | não |
| 6 | **Screenshot of the bug** | Upload de arquivo (*) | não |
| 7 | **What would you add next?** | Caixas de seleção: *Online multiplayer* · *Local 2 players* · *Mixed / women's divisions* · *Beach ultimate* · *Real club teams* · *Better tutorial* · Outro | não |
| 8 | **Want your team in the game?** Team name, city and colors. | Resposta curta | não |
| 9 | **Game version** | Resposta curta (ex.: 0.1.3; aparece no canto do menu) | não |
| 10 | **Email, if you want an answer or news about updates** | Resposta curta | não |

(*) O upload de arquivo obriga a pessoa a entrar numa conta Google. Se preferir que ninguém
precise de login, troque a pergunta 6 por: *"Link to a screenshot (optional)"* (resposta curta).

## Onde o link fica

- **Jogo:** `scripts/hud.gd`, constante `FEEDBACK_URL`. Vale a partir da próxima versão gerada.
- **Site:** `site/index.html`, constante `FEEDBACK` (perto do fim do arquivo).
