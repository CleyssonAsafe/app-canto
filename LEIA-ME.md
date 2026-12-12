# Treino de Canto

App web (um arquivo, `index.html`), sem servidor nem conta. Tudo fica salvo no próprio aparelho.

## Abas
- **Afinador**: teclado com a nota de referência (som de teclado), nome da nota com oitava (Dó4 = Dó central) e medidor em cents. Com "Medir contra esta nota" ligado, a barra verde só enche se você segurar 2 s afinado; saiu da nota, zera.
- **Escalas**: Escala maior (sobe e desce), 5 notas, Arpejo 1-3-5-8 e Nota longa (4 s, sobe meio tom). Faixa de voz e nota inicial escolhíveis. Só avança quando a nota fica afinada por 0,8 s (4 s na nota longa). No fim: % do tempo afinado, notas acertadas, nota mais difícil e "Repetir meio tom acima".
- **Evolução**: gravações com data (botão Compartilhar abre o menu do celular para mandar no WhatsApp de quem avalia) e histórico por exercício.
- **Aquecer**: textos editáveis de respiração, aquecimento e anotações das avaliações.

O botão **Gravar** no topo grava qualquer coisa; os exercícios gravam sozinhos se a opção estiver ligada. A gravação inclui a nota do teclado e a voz. Enquanto o teclado toca, o app não escuta o microfone (pra não confundir o som do alto-falante com a voz).

## Rodar no Mac
    cd ~/Documents/Projetos/app-canto && python3 -m http.server 8765
Abrir http://localhost:8765

## Celular
O microfone só funciona em endereço https. Precisa hospedar a pasta em algum lugar com https e depois, no celular, "Adicionar à tela de início".

## Créditos
Som de piano: Salamander Grand Piano, de Alexander Holm (CC-BY 3.0). Ver `piano/CREDITOS.txt`.
